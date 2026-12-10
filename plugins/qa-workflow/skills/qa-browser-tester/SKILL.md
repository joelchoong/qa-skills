---
name: "qa-browser-tester"
description: "Test a web page or flow in a real browser (built-in browser pane, Claude in Chrome or Playwright) step by step, with saved screenshots and a pass/fail report. General; read-only unless the user says otherwise."
---

# QA browser tester

Drives a real browser through a page or flow, checks what it should do against what it does, saves a screenshot at every step and hands back a pass/fail report with evidence. It is the generic engine: `qa-test-plan` (the main QA workflow) hands it an approved test plan to run, and a project's domain skill adds its own checks on top. It never assumes a project: project facts come from the project's QA setup (provided by the project's own plugin, if any).

## 1. Before testing

1. Get the target: URL (or repo and route), what the page or flow should do, and the account or data to use. If the expected behaviour isn't written down, ask for it or the ticket. Don't invent expectations.
   Also get **how to reach the starting state**: any login, and every choice or entry needed before the page under test (the plan's Setup 0, when there is a plan). If it isn't written down, ask. Don't guess the path.
2. Decide the mode:
   - **Read-only** (default): open, look, scroll, click through, read. Nothing that creates, edits or deletes a record, sends a message, pays or submits a real person's details.
   - **Interactive**: only when the user says so, and only on staging, a demo repo, a throwaway account, or a live link the user gives for a walkthrough (then only up to the agreed stop point).
3. Ask once (AskUserQuestion) only what isn't clear: the stop point, and who enters any data (the user gives demo data or types it themselves).
4. Read the project's QA setup first, if it has one.
5. Create the run folder (section 6) before the first screenshot.

## 2. Pick the browser

- **Built-in browser pane (default)**: `preview_start` with the link. Its screenshots are saved as files (the path shows as "Image source" under each screenshot), so copy each one into the run folder with its step name. The cloud shell and the Mac VM may not reach the site, so don't plan on Playwright there.
- **Claude in Chrome (MCP)** when the user asks for it or wants a recording: call `tabs_context_mcp` first, open a new tab with `tabs_create_mcp`, never reuse an old tab ID. Use `navigate`, `read_page` or `find` to locate things, `computer` to click and type, `form_input` for fields, `read_console_messages` (filter with a pattern) and `read_network_requests` for errors, and `gif_creator` to record a multi-step flow (name the file, add frames before and after actions).
- **Playwright (headless Chromium)** for scheduled cloud runs on sites the cloud can reach. Same steps; take screenshots at each stage.

Set up the page: decline optional cookies; set the viewport to desktop 1280x800 (`resize_window`). Screenshots come back about 800 px wide; say so if the user needs sharper images. Reset the viewport (`preset: desktop`) when done.

## 3. Browser handling

- Never trigger `alert`, `confirm` or `prompt` dialogs; they freeze the session. If a page opens one, say so in the report instead of clicking through.
- After 3 failed attempts at the same step, stop and report what was tried.
- **Wait about 1 second after each scroll** before a screenshot; lazy-loaded content otherwise shows as blank space.
- **Click by coordinate from a fresh screenshot** when a viewport size is set; `ref` clicks can miss under emulation ("outside the viewport").
- **Scrolling modals**: if a modal's list won't scroll back up, scroll its container with `javascript_tool` (set `scrollTop = 0` on the scrollable parent), then screenshot again. Check a field is visible before clicking into it, or the click lands on something else.
- **Pop-ups are steps**: surveys, confirmations and alerts get their own screenshot and log row before being dismissed.
- Read exact figures and lists with `get_page_text` or `javascript_tool` (prices, names, dates, image alt text for logos) instead of reading them off a screenshot.

## 4. Run the test

One screenshot per step, named `NN-<step>-<what>.jpg` (e.g. `03-checkout-error-modal.jpg`).

**Running a test plan** (from `qa-test-plan` or `nexus-qa-testing`): run in plan order, one test ID at a time. Announce each as `<ID> · <Label> · <test>` (e.g. `C2 · Calculation · Discount stacking`), name its screenshots by ID (`C2-discount-stacked.jpg`, `C2a-`, `C2b-` for more), and record exactly what the browser showed so `qa-test-plan` can compare it with Jira, Figma and the code. When a test has a Figma frame, capture the browser at the same state and width as the frame so the two can be compared side by side. Without a plan, walk the flow as below.

1. Load the page and take a screenshot. Note the URL it ends on.
2. Walk the happy path step by step, one screenshot per step.
3. On every screen check: numbers add up (recalculate, don't trust the page), pre-selected options, missing or broken values, when validation errors appear (on the field or only after submit) and whether prefilled values are wrongly flagged, copy (typos, wrong language in English or Bahasa Malaysia, expired dates, numbers that don't match the source, broken links).
4. Then the edges: empty and invalid input, back and refresh in the middle of the flow, a slow or failed request, the longest and shortest content. For codes or discounts: valid, stacked and invalid entries.
5. Repeat the key steps at **mobile width (about 390 px)** and **desktop (about 1280 px)**.
6. Check the console and network after each step: errors, 4xx or 5xx responses, failed assets.
7. For a reported bug, reproduce it first. If it doesn't reproduce, say so and list exactly what was tried.

## 5. Stop and ask (never decide alone)

- **Logins and gates before the page under test**: a login, 2FA, captcha, or a selector, form or extra screen the plan didn't cover. Stop, screenshot it, and ask the user what to do to reach the intended state. The user does logins, 2FA and captchas themselves in the browser; never type a password. Then carry on, and record the steps in the plan's Setup 0 (or the log) for next time.
- **Declarations or consents** on someone's behalf: screenshot the blocker, then ask the user to tick it themselves or to skip it.
- **Personal details**: if a page shows a real person's name, IC, phone, email or address, stop. Don't edit it or paste it in chat. Ask whether it is demo data.
- **Anything that submits, sends, pays or creates an account.**
- **Redact before saving**, never by guessing positions on a screenshot:
  1. Before the screenshot, use `javascript_tool` to find the personal fields on the page (name, IC, passport, phone, email, address, plate if the user wants it hidden) and hide them on screen only: e.g. set their text to transparent with a solid dark background. This changes the display for a moment, never the data, and nothing is typed or submitted.
  2. Take the screenshot, then undo the styling.
  3. Open the saved image and check every personal field is covered. If anything shows, black out that area using the field's exact position from the page, and check again.
  4. Add `-REDACTED` to the file name. Never paste personal details in chat.

## 6. Save

- Use the folder the calling skill or the project's QA setup names. Otherwise `qa-runs/YYYY-MM-DD-<site>/` inside the folder the user has connected.
- Each run folder holds the screenshots, any recording and `log.md`. Build in the cloud, then write into the user's folder with `device_commit_files`, or write straight there with `device_bash`.

## 7. log.md and report

Header: site and link, date and time (MYT), device and viewport, test data used, mode, stop point, who entered any data. Then:

| # | Step | Screenshot | Expected | Actual | Result |
|---|---|---|---|---|---|

When running a test plan, use the `qa-test-plan` results table instead (ID, Label, Test, Jira says, Code does, Browser shows, Verdict, Evidence), grouped by label.

- **Result** is Pass, Fail or Blocked. Never mark Pass without evidence (screenshot, console line or network row).
- **Retry once before Fail.** If a check fails, reload or redo the step once (wait about 2 seconds for slow loading). Passes on retry → Pass, noted "passed on retry" (a sign of slowness worth watching). Fails twice → Fail, with both attempts' screenshots. Never retry a step that submits, pays or sends.
- For each Fail: severity (blocks the flow, wrong but usable, cosmetic), the evidence, and the likely cause if the page source makes it clear. Say "not sure" when it isn't.
- End with "Not covered yet".

In chat, reply short: what was covered, the stop point, the Fails that matter, and the folder. If a Fail is a new issue for engineering, offer the project's ticket-writing skill. Don't file it without the user's OK.

## Rules

- Read-only by default. Ask before anything that writes.
- Never type real customer data, passwords or payment details. Never pay.
- Report what the browser showed, not what the code says it should show.
- Nothing leaves without OK: don't send, post or file the report anywhere unless asked.
- Generic skill: never name a project's own skills or facts here; they belong in the project's QA setup and domain skill.