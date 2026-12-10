---
name: "flowchart"
description: "Draw a process, workflow or decision flow as a clean flowchart (start, steps, yes/no decisions, loops, stop points, legend), inline or as a saved page. Generic; a project's own brand skill adds its colours."
---

# Flowchart

Turns a process into a flowchart people can follow without explanation. Generic: it never assumes a brand. If the work belongs to a project with a brand skill (installed with the project's own plugin), use that skill's colours, fonts, logo and save places on top of this method.

Not for: charts of numbers (`dataviz`), screens and UI (`feature-mockup`), brainstorm boards (the Whiteboard type).

## 1. Get the flow right first

List, in order:
- **Start and end** (what triggers it, what "done" looks like).
- **Steps** (verb first, e.g. "Run next test ID") and **who or what does each** (a person, a skill, a system).
- **Decisions** (a yes/no question) and where each branch goes.
- **Loops** (where a "no" or "more" returns to) and **exits** (stops, plan-only, errors).

If a branch's destination isn't clear from the source, ask once before drawing. Don't invent steps.

## 2. Layout rules

- **One main column, top to bottom.** Side exits go to the **right**; loops return on the **left** as L-shaped arrows to the step they repeat.
- **Shapes:** pill = start and end; rounded box = step (title + subtitle of 5 words or fewer); diamond = decision (a short question ending in "?"); plain bordered box = stop or exit.
- **Every decision has both branches labelled** (Yes / No, or the condition) next to the arrow, never on it.
- Lines never cross boxes or labels; arrows stop at box edges. Same-type boxes are the same size.
- Keep it to about 12 shapes. Bigger flows: an overview, then one chart per sub-flow.

## 3. Colour by role, not by step

Pick at most 4 roles plus decisions, and add a one-line legend at the bottom. Default roles: **who starts / ends**, **project layer** (project-specific facts and skills), **generic skill or system**, **decision**, **done**. Without a brand skill, use the neutral theme ramps (inline) or neutral hex (saved pages). With a brand skill, use its role mapping.

Text on a coloured fill uses the darkest shade of that fill's family (or white on strong fills). Check contrast.

## 4. Output

- **Quick look in chat:** an inline visual. Leave out click actions (sendPrompt) unless asked: clicking them shows a safety warning in the app.
- **To keep or share:** a self-contained HTML page (inline SVG, explicit hex colours, no theme variables), saved where the project's brand skill says, otherwise in the folder the user has connected; or published as an artifact if it will be shared.
- **In Figma / FigJam:** only when asked, through the Figma connector, and for a company's file only through that project's skill.

## 5. Check before showing

Render saved pages with Playwright and look at the screenshot: no overlaps, no clipped text, every decision has two labelled branches, loops land on the right step, legend matches the colours used.

## Rules

- Generic skill: never name a project's colours, logo or files here; they belong in the project's brand skill.
- Never draw a company's logo or brand without its brand skill.
- Nothing is published or sent without the user's OK.