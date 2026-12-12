---
name: "qa-test-plan"
description: "The main QA workflow: read the Jira ticket, the Figma design and any code, flag where they disagree, write an approved test plan, then run it on a URL and report Jira vs Figma vs code vs browser per test, labelled by test type."
---

# QA test plan (main QA workflow)

One workflow for all QA: **sources → plan → approve → run → report**. It compares up to four versions of the truth, because they often disagree:

- **Jira says**: what was asked (ticket, acceptance criteria, comments, linked specs).
- **Figma shows**: what was designed, when a design is available.
- **Code does**: what was built, when the code is available.
- **Browser shows**: what the user actually gets on the URL.

This is a generic skill: it never assumes a project. Project facts (how Jira is reached, the Figma file, code access, environments, run folder, domain skill) come from the project's QA setup (from the project's own plugin, e.g. a `<prefix>-qa-setup` skill; otherwise a `QA-SETUP.md` in the folder the user has connected; otherwise ask the user).

Skills it uses:
- `nexus-qa-testing` writes the plan (format, labels, edge cases, approval gate, coverage). Follow it for steps 3–4.
- `qa-browser-tester` runs the plan in the browser (browser handling, screenshots, stop-and-ask, redaction).
- The project's **domain skill**, if it has one (named in its QA setup), adds expert checks for that product.

**Plan first, always.** Steps 1–4 come before any browser work. Don't open the URL to explore or start testing until the plan, including how to reach the starting page (Setup 0), is approved, unless the user says to skip approval. Plan-only requests can stop after step 4.

## 1. Get the inputs

Read the project's QA setup first. Then ask once (AskUserQuestion) only for what's missing:

- **Jira**: if a Jira connector is connected for this project, read the ticket, linked issues and comments with it. Otherwise ask the user to **paste the ticket**: title, description, acceptance criteria, and any comments or linked tickets that change the rules. Save it as `jira.md` in the run folder so the plan and verdicts can be traced back to it. If anything is cut off or unclear, ask before planning. A spec, PRD or `nexus-feature-design` output counts as the "Jira" source too.
- **Figma**: if the project has a Figma design, its QA setup names the project skill that reads it (a company's Figma belongs to that company, so this generic skill never opens it directly). Use that skill to get the frames for this feature: name, node link, screenshot. Read-only: never edit a design. No design, or no project skill for it → the Figma column is "n/a: no design".
- **Code**: the repo and branch (from the QA setup, or ask). With no code access, the Code column is "n/a: no code access" and the comparison is Jira vs browser.
- **URL**: where to run it (staging, live, local), and the test data or account. Never real customer data.
- **Getting to the starting page**: what has to happen between opening the URL and the page or state under test. Ask; don't guess. Does it need a login (which test account; the user logs in themselves, Claude never types a password), a choice or form first (e.g. pick a product, plan or region, enter sample details), a particular record, cart or feature flag, or a language or region setting? If the user doesn't know yet, write down what is known and make the rest an open question at the approval gate.
- **Domain skill**: the one the QA setup names, if any.
- **Mode**: plan only, plan + run (default), before/after (a baseline run on the current build before the ticket is built, then the same tests again once it ships), or **retest** (only the failed and blocked tests from the last run, after a fix).

## 2. Read and compare the sources

1. **Jira**: list every acceptance criterion as AC1, AC2, … Pull business rules out of the description and comments too. Note anything vague.
2. **Figma** (when available, through the project skill): for each AC that has a screen, get its frame (name and node link) and note what it shows: copy, layout, values, and states (empty, error, loading, disabled). Save frame screenshots as `figma-<frame>.png` in the run folder when possible.
3. **Code** (when available): for each AC, find where it is built (route, component, function, validation, API call) with `file:line`. Read with `device_bash` (grep, cat) on the user's computer; never edit the code.
4. **Source check table**, one row per AC or rule:

| AC | Jira says | Figma shows (frame) | Code does (file:line) | Match |
|---|---|---|---|---|

   Match is **Same**, **Differs** (say which pair), **Missing in design / code**, **Only in design / code** (not in Jira) or **n/a** (no design or no code).
5. Every Differs, Missing or Only-in row becomes a test (label **Source gap**) and an open question for the user or the PM. Don't decide which source is right.

## 3. Write the plan

Follow `nexus-qa-testing` (main scenarios, edge cases, labels, coverage), with these additions:

- Every test has a **label** and an ID with the label's prefix: M Main flow, V Validation, C Calculation, E Edge case, G Source gap, U UI and copy, D Device, R Regression.
- **Sweep the QA checklist** (`nexus-qa-testing`, `references/qa-checklist.md`): every input field gets a data-driven validation test, every positive test a negative partner, combined rules a decision table, and the plan says which checklist sections were checked and don't apply.
- Add the **domain skill's checks** as tests, if the project has one (its field formats and limits feed the validation tests).
- Each test lists **which source it checks**: Jira AC, Figma frame, code `file:line`, or several. Give UI and copy tests their Figma frame.
- Start the plan with **Setup 0: Get to the starting page**: from opening the URL to the page or state under test. One action per step: the login, every selection and every entry, with the fake test data to use. Mark steps only the user can do (login, 2FA, captcha) **You do this**. Every test begins with "Do Setup 0." (or a later setup built on it). If the URL opens the page directly, Setup 0 is one step: "Open <URL>."

Write the plan in the **readable test format** (section 8), so someone who isn't a QA tester understands each test at a glance. The plan's tests become the results rows.

## 4. Approval gate

Show **Setup 0** first and ask the user to confirm it reaches the right page: "Is this how to get to <page>? Anything to log in to, choose or fill in first?" Then show the source check table and the plan table (grouped by label). Ask the user to approve, drop or add. Don't run until Setup 0 and the plan are both approved. Save the approved plan as `plan.md` in the run folder (section 7). Stop here in plan-only mode, or when no URL was given yet: say the plan is ready and ask for the URL. **When the URL comes later, carry on from step 5** with the saved `plan.md`; don't re-plan, and ask for approval again only if the plan changed (e.g. the ticket or design was updated since).

## 5. Run the plan on the URL

Use `qa-browser-tester` and the domain skill.

**First, reach the starting page with Setup 0.**
- For a **You do this** step (login, 2FA, captcha): open the page, say exactly what is needed, and wait until the user says it's done. Never type a password.
- If the page doesn't match what Setup 0 expects (a login wall, a selector or form, a redirect, an extra screen, a cookie or region prompt it didn't mention), **stop and ask the user what to do to reach the intended state**. Screenshot it and say what you see. Don't click through by guessing.
- Add the user's answer to Setup 0 in `plan.md` and note it in `log.md`, so later runs and retests reuse it without asking again.
- If the starting page can't be reached, mark the tests that depend on it **Blocked** with the reason and ask how to proceed.

Then run **in plan order, one test ID at a time**:

1. Announce the test in the log and in a short chat progress line, e.g. `C2 · Calculation · Discount stacking`.
2. Do the steps. Save screenshots named by test ID: `C2-discount-stacked.jpg` (more than one: `C2a-`, `C2b-`).
3. Record what the browser showed, in exact figures and text. For a test with a Figma frame, capture the browser at the same state and width as the frame and note every difference: copy, layout, colour, states, missing or extra elements.
4. For a **validation test**, try each input row in turn: type it, leave the field (Tab), then submit. Record the exact message, where and when it showed, and whether it cleared once fixed. Check the field's limits in the page (`maxlength`, `type`, `inputmode`, `required`) with `read_page` or JavaScript and note them. Never force past the page's own checks (e.g. re-enabling a disabled button) on live; on a test environment only with the user's OK.
5. Follow all stop-and-ask rules (declarations, personal details, submit, payment) and redact before saving.
6. A test that can't be run is **Blocked** with the reason; carry on with the next test.
7. **Log as you go, so a run can resume.** After each test, write its row to `log.md` straight away (ID, result, evidence files). If the run stops (computer asleep, connection dropped, session ended), "continue the run" reads `log.md`, finds the last finished test ID and carries on with the next one in the same run number. Don't redo finished tests.

### Before/after evidence

When the ticket isn't built yet, offer a **before** run on the current build, so the fix can later be proven against it.

- **Screenshots are the main evidence** for every test: one test, one state, exact figures and text visible. Prefix them: `BEFORE-M1-continue-disabled.jpg`, later `AFTER-M1-continue-enabled.jpg`, same test ID and same viewport, so each test has a matching pair.
- **Record a GIF only for the main bug** (the repro in the ticket, usually M1), where the problem is an interaction a still can't show (e.g. tapping a button and nothing happens). Use Claude in Chrome's GIF recorder (the built-in browser can't record), named `BEFORE-M1-repro.gif` / `AFTER-M1-repro.gif`. If Chrome isn't connected, use a numbered screenshot sequence instead (`BEFORE-M1a-`, `M1b-`, `M1c-`).
- The before run records what the browser shows today; no verdicts (the bug is expected). Save it in the same run folder and log it in `log.md` under **Before (baseline)**, with date, URL and viewport.
- The after run repeats the same tests the same way; results then carry Before and After columns, and Evidence lists both files.

## 6. Verdicts

Compare the columns for each test:

| Jira | Code | Browser | Verdict |
|---|---|---|---|
| as asked | as asked or n/a | as asked | **Pass** |
| as asked | as asked | different | **Fail: build/deploy** (code is right, browser isn't: config, data, cache or wrong version) |
| as asked | different | follows code | **Fail: code** |
| as asked | n/a | different | **Fail** (cause unknown without code) |
| asked A | built B | shows B | **Check Jira** (Jira may be outdated or the build drifted; ask the PM which is right) |
| silent or vague | any | any | **Spec gap** (ask) |
| any | any | couldn't test | **Blocked** |

With a Figma frame, also:

- Browser differs from Figma (copy, layout, colour, states, missing or extra elements) → **Design remark**, not a Fail: highlight the row and describe each difference in the remarks. The test's Pass / Fail comes from Jira (and code) only. Small spacing or alignment differences are mentioned briefly, not itemised.
- Jira and Figma disagree with each other → **Check spec** (ask the PM or designer which is right; don't pick).
- No frame for the screen → Figma column "n/a".

Never mark Pass without evidence (screenshot, console line or network row).

## 7. Report and save

Run folder: the one the project's QA setup names; otherwise `qa-runs/YYYY-MM-DD-<ticket or feature>/` inside the folder the user has connected (if none is connected, ask the user to connect one).

It holds `jira.md` (the ticket as pasted or read), `plan.md`, `log.md`, `results.xlsx` and the screenshots. Each run also adds one line to the **run index**, `README.md` in the folder above the run folders (create it if missing): date, ticket, mode and run number, counts per verdict, number of design remarks, and the folder name.

**Runs are numbered, not overwritten.** Each run of the same plan is run 01, 02, 03… (screenshots prefixed `R01-`, `R02-`; before/after keeps its `BEFORE-` / `AFTER-` prefixes). `results.xlsx` keeps one results tab per run with the same test IDs, so a test can be followed from Fail to Pass. A **retest** run repeats only the failed and blocked tests from the last run, the same way, and copies the rest forward marked "not retested". `log.md` has:

1. **Header**: ticket, URL, environment, how the starting page was reached (Setup 0, and any changes made during the run), date and time (MYT), device, test data, Figma file and frames or "no design", code branch or "no code access", domain skill.
2. **Source check table** (section 2).
3. **Results in the detailed table, grouped by label**, one heading per label (`### M · Main flow`, `### C · Calculation`, …):

| Date | Test No. | Label | Description | Steps | Expected result (Jira) | Figma shows | Code does | Actual result (Browser) | Pass / Fail | Evidence | Tested by | Tester comments |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

   In `log.md`, write each result as a test card (section 8), grouped by label. Write the same results to a colour-coded `results.xlsx` laid out as in section 8 (header row light blue; Pass cell green; Fail cell red on an orange row; N/A or Blocked grey; frozen header, filters, wrapped text). Steps must be followable by a new tester; actual results give exact text and figures. **Evidence is clickable**: the Evidence cell links to the test's main screenshot, and the **Evidence tab** lists every file with its own link (Test No. | File | What it shows), using relative paths so they open from the folder on any computer. No spill-over evidence columns. Rows with a design remark are highlighted yellow.
   After the user reviews the verdicts, update both files and note their call in Tester comments.

   **First tab of `results.xlsx`: Read me.** The results sheet comes second. Read me has, top to bottom:
   - **Run summary**: ticket, URL, environment, date and time (MYT), tester, Figma frames or "n/a", code branch or "n/a".
   - **Counts**: tests per verdict (Pass, Fail, Fail: build/deploy, Fail: code, Check Jira, Check spec, Spec gap, Blocked), plus the number of design remarks and per label, as formulas over the results sheet so they stay right after the user's review.
   - **Legends**: the 8 labels (M, V, C, E, G, U, D, R) and what each verdict means, one line each.
   - **Two workflow images** at the bottom, in this order:
     1. **Overview** (left to right: plan, run, feedback), about 700 px wide, captioned "How a QA check works". For readers who aren't testers.
     2. **Workflow detail** (the step-by-step chart), about 400 px wide, captioned "How this run was done (workflow version <date>)".
     Use the project's images if its QA setup names them; otherwise the two images in this plugin's `assets` folder (`qa-check-overview.png`, `qa-run-workflow.png`).

4. **Summary**: counts per verdict and per label; the Fails ranked by severity (blocks the flow, wrong but usable, cosmetic); the Check Jira, Check spec and Spec gap questions for the PM or designer.
5. **Not covered**: what this run didn't test, always including the standing gaps unless they were checked: real iPhone Safari and Android Chrome (only browser widths were emulated), accessibility (screen reader, keyboard, contrast), tracking and analytics events, page speed, server-side validation (only the browser's checks were tried), security beyond the basic checks, load. Add anything else skipped or blocked. Show the same list on the Read me tab.
6. Anything extra the domain skill adds (e.g. a comparison block).

In chat: short summary, the Fails and questions that matter, and the folder. Offer the project's ticket-writing skill for each new bug (one ticket per bug, citing the test ID and screenshot). Don't file or comment on Jira without the user's OK.

## 8. Readable test format

One format for the plan, the log and the Excel, written for someone who isn't a QA tester.

**Plan and log: an overview, then one card per test.**

1. **Overview table** at the top, one line per test: ID | Label | What it checks | Priority (and Result, in the log).
2. **Setups**: always **Setup 0: Get to the starting page** first (section 3). Then other steps that several tests share (e.g. getting to the add-ons page) are written once as a numbered setup, "Setup A: …", and tests start with "Do Setup A." instead of repeating them.
3. **One card per test**, grouped under a heading per label:

```markdown
### M1 · Main flow · High
**What it checks:** <one plain sentence, no codes>
**Covers:** AC1, AC2 · **Checks:** Jira (+ Figma frame / code if used)

**Steps**
1. <one action, starting with a verb; on-screen names in bold>
2. ...

**Expected result**
1. <one checkable point>
2. ...
```

   In the log, each card adds:

```markdown
**Actual result**
1. ✓ / ✗ <what the browser showed for expected point 1, with exact text or figures>
2. ...

**Result:** Pass / Fail / Blocked · **Remarks:** <design remarks, retries, anything odd; "none" if none> · **Evidence:** <file links>
```

**Writing rules**
- One action per step, starting with a verb (Open, Tap, Select, Type, Check). Button and field names exactly as on screen, in bold.
- Expected results are numbered, checkable points. No AC codes in the wording (they go in Covers), no "works correctly", no shorthand like "390x844" without saying what it is ("phone-size screen, 390 px").
- Actual results are numbered to match the expected points one for one, each starting with ✓ (as expected) or ✗ (different), so a reader can scan down the ticks.
- Never put several steps or points on one line, in markdown or in Excel.

**Excel (`results.xlsx`), one workbook per ticket:**
- Tabs in this order: **Read me**, **Test cases** (the approved plan, results empty), **Results · R01** (one tab per run), **Evidence**, **Open questions**. No separate test-cases file.
- Results columns: Test No. | Label | What it checks | Steps | Expected result | Actual result | Pass / Fail | Remarks | Evidence | Date | Tested by. Add **Figma shows**, **Code does** or **Before** only when the run uses them; when they're n/a, say so once on the Read me tab instead of a column of "n/a".
- Validation tests (data-driven): the Expected cell has one line per input row, "1. (empty) → <message>", and the Actual cell the same numbers with ✓ / ✗.
- Steps, Expected and Actual cells: one numbered line per step or point (line breaks inside the cell), wrapped, rows tall enough to show every line, steady column widths (about Steps 50, Expected 40, Actual 45 characters).

## Rules

- Read Jira, Figma and code; never write to any of them without the user's OK.
- Don't decide which source is right when they disagree; report it.
- Plan first: no browser work until the plan and Setup 0 are approved, unless the user says to skip approval.
- Never guess the way to the starting page. If a login, choice or extra screen is in the way and Setup 0 doesn't cover it, stop and ask.
- All `qa-browser-tester` rules apply: read-only by default, never real customer data, never pay, redact, nothing leaves without OK.
- Generic skill: never name a project's own skills or facts here; they belong in the project's QA setup and domain skill.