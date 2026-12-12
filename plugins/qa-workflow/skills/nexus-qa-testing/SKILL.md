---
name: "nexus-qa-testing"
description: "Turn a feature description, spec or ticket (and design and code, if available) into a reviewed, labelled test plan: scenarios, edge cases, source gaps and AC coverage. The plan step of any QA workflow."
---

# QA testing (Nexus): the test plan

Think like a QA tester: work out what could break before anyone builds or ships, and check every acceptance criterion has a test. The output is a test plan a person approves, not a list to trust blindly.

This is the **plan step** of QA. Use it on its own when only a plan is wanted, or inside a feature-to-release pipeline. If a test-run workflow is installed (for example `qa-test-plan`), it calls this skill for the plan and then runs it. The plan format here is the one format every QA run uses.

## When to use

- "Write test cases for this feature", "QA this", "what could go wrong?", "find the edge cases", "does this meet the acceptance criteria?"
- After `nexus-feature-design` (its spec is the ideal input), or on any feature description, ticket or user story.

## Inputs

- **Required:** a feature description, spec, ticket or user story.
- **Helpful:** acceptance criteria, the design (e.g. Figma frames), the code (repo and branch), who uses it, platforms (web, iOS, Android), anything out of scope, and a domain skill for the product if one is installed (it adds its own checks).
- **Starting point:** how a tester reaches the page or state under test: login and account type, and every choice or entry needed first. If it isn't known, ask; don't guess. Anything still unknown goes under Open questions.
- Missing acceptance criteria: say so, write the plan against what the feature promises, and list the criteria you assumed as **A1, A2, ...** (never AC numbers, which belong to the spec). Ask the person to confirm them at the gate.
- Unknown limits (sizes, counts, times): use placeholders such as `<MAX_SIZE>`, never a guessed number.

## Steps

1. **Read the feature and restate it** in one or two lines: who does what, and what should happen.
2. **List the acceptance criteria:** given ones as AC1, AC2, ...; assumed ones as A1, A2, ...
3. **If a design or code is available, compare them with the spec**: one row per AC with what the design shows (frame) and what the code does (`file:line`), and whether they are Same, Differ (say which pair), Missing, Only in design / code, or n/a. Each mismatch becomes a Source gap test and an open question. Don't decide which side is right.
4. **Write Setup 0, then the main scenarios.** Setup 0 is how to get to the starting page: login, choices and entries, one action per step, with fake test data. Steps only the user can do (login, 2FA, captcha) are marked **You do this**. Then the normal paths a user takes, one per scenario, each starting from Setup 0, with steps and the expected result.
5. **Sweep the QA checklist** in `references/qa-checklist.md` (test design techniques, input validation, validation behaviour, navigation and session, screen states, UI and copy, devices, accessibility, security basics, data, regression), plus any domain skill's checks. For each section decide whether it applies; turn what applies into tests and note the rest as "Checked, not applicable". Keep only what is plausible for this feature, never the whole list.
   - **Every input field gets validation coverage**: required, length, format, characters, boundaries, and how the error shows and clears. Use equivalence classes and boundary values to pick a few inputs, not every possible one. One data-driven V test per field (or group of similar fields).
   - **Every positive test has at least one negative partner** (the same action with bad input, wrong state or no permission).
   - **Rules that combine** get a decision table; **flows with states** get a state-transition test, including one move that must not be allowed.
6. **Label every test** (table below) and give it the label's ID prefix.
7. **Stop and review (the gate).** Show Setup 0 first and ask the person to confirm it reaches the right page ("anything to log in to, choose or fill in first?"). Then show the source check (if any), one line of checklist sections **checked, not applicable**, and the tests as a short table grouped by label (about 15 rows at most; group similar edge cases into one row) with a recommendation per row: *keep*, *drop* or *ask*. Ask the person to approve, drop or add before writing the final plan. Don't skip this: a model can't tell which edge cases the business actually cares about.
8. **Check coverage:** map every AC (and A-criterion) to at least one test. An AC with no test is a gap; a test with no AC is either an edge case or a missing AC, so say which under the Coverage table.
9. **Write the final test plan** in the format below, using only the approved items. **One expected result per test:** if the rule behind it is unknown, write "Blocked: see Open question N" instead of listing possible outcomes.

## Labels

| Label | Prefix | Tests |
|---|---|---|
| Main flow | M | The normal path for each AC |
| Validation | V | Per field: required, length, format, characters, boundaries; when errors show, their wording, clearing, and that invalid input can't be submitted |
| Calculation | C | Prices, totals, discounts, tax; recalculated by hand |
| Edge case | E | Boundaries, states, repetition, failure, time |
| Source gap | G | Where the spec, the design and the code disagree, or one is missing |
| UI and copy | U | Text, language, layout, broken or missing values |
| Device | D | Mobile and desktop widths, platforms |
| Regression | R | Nearby features the change could have broken |

## Output format

```markdown
# Test plan: <feature>

**Feature:** <one-line restatement>
**Sources:** <ticket / spec>; design: <file and frames or "no design">; code: <repo@branch or "no code access">
**Acceptance criteria:** AC1 ... ACn; assumed: A1 ... An

## Source check (when a design or code is available)
| AC | Spec says | Design shows (frame) | Code does (file:line) | Match |
|---|---|---|---|---|

## Overview
| ID | Label | What it checks | Priority |
|---|---|---|---|
| M1 | Main flow | ... | High |

## Setups (steps several tests share, written once)
**Setup 0: Get to the starting page**
1. Open <URL>.
2. Log in with the <type> test account. **You do this**
3. Select **<option>** ...

**Setup A: <name>** (starts from Setup 0)
1. ...

## Tests
### M1 · Main flow · High
**What it checks:** <one plain sentence>
**Covers:** AC1 · **Checks:** spec (+ design / code)

**Steps**
1. Do Setup 0, then Setup A.
2. <one action, starting with a verb; on-screen names in bold>

**Expected result**
1. <one checkable point>
2. ...

## Coverage
| AC | Tests |
|---|---|

## Open questions
- ...
```

**Checks** says which source the test verifies: spec, design, code, or several. UI and copy tests name their design frame. Priority comes from risk (how bad if it breaks × how likely or how often used): **High** = blocks release if it fails (say why); **Medium** = fix before or soon after release; **Low** = nice to check.

**Validation tests are data-driven:** one card per field, the steps once, then a table of inputs. Every row is one checkable point; the log adds an Actual column with ✓ / ✗.

```markdown
### V1 · Validation · High
**What it checks:** The phone number field accepts only a valid mobile number and explains what's wrong.
**Covers:** AC2 · **Checks:** spec + design

**Steps**
1. Do Setup 0.
2. Type each value below into **Phone number**, then press Tab to leave the field.
3. Tap **Continue**.

**Expected result**
| # | Input | Expected |
|---|---|---|
| 1 | (empty) | "<required message>" under the field; **Continue** doesn't move on |
| 2 | `<MIN_LEN>-1` digits | "<format message>" |
| 3 | letters `abc` | Letters can't be typed, or "<format message>" |
| 4 | valid fake number | No error; **Continue** moves on |
| 5 | fix row 2's value | Error clears without reloading |
```

Unknown messages and limits stay placeholders and go to Open questions.

When a test-run workflow runs the plan, it adds the columns **Spec says / Design shows / Code does / Browser shows / Verdict / Evidence** to the same IDs.

## What good looks like

- Every AC has at least one test; every test says which AC it covers and which source it checks.
- Every test has a label and an ID with that label's prefix.
- Steps a new tester could follow without asking anything; expected results that can be checked (no "works correctly").
- **Readable by someone who isn't a tester:** one card per test, never a table cell crammed with steps. One action per step, each on its own line, starting with a verb. Expected results as numbered points, one per line, in plain words; AC codes only in Covers, never in the wording.
- Edge cases specific to this feature, not a generic checklist pasted in. The checklist sweep is shown as "checked, not applicable", not as padding tests.
- Every input field has validation coverage, and every positive test has a negative partner.
- Each test checks one thing and doesn't depend on another test having run (it starts from a setup).

## Never

- Don't invent business rules: put unknowns under Open questions.
- Don't decide whether the spec, the design or the code is right when they disagree.
- Don't mark a test High without saying why it blocks release.
- Don't include real customer data in test data; use clearly fake values.

## Verify

End every run with this, filled in with counts and named exceptions (don't copy the lines as they are):

```markdown
## Verify
- Checked: <N> ACs (and <N> assumed A-criteria) mapped to <N> tests (<N> High); tests per label: <M n, V n, ...>; <N> source gaps; <N> edge cases approved, <N> dropped; Blocked tests: <IDs or none>.
- Not checked: <anything you couldn't confirm, e.g. no code access, platform behaviour, real data limits>
- Review next: <the 1-3 tests a person should look at first>
```

## Reference: edge-case categories

Quick prompts. The full sweep, with test design techniques and per-field validation inputs, is in `references/qa-checklist.md`.

| Category | Ask | Examples |
|---|---|---|
| **Inputs** | What if the input is empty, too long, the wrong type, or has odd characters? | Blank title; 500-character name; emoji; leading spaces; pasted rich text |
| **Boundaries** | What happens at, just below and just above every limit? | 0, 1 and max items; first and last day of a month; exactly the limit |
| **States** | What if the item is new, edited, deleted, archived, or in progress? | Editing something another tab just deleted; completing an already-completed item |
| **Time** | Do dates, time zones, daylight saving, leap years or "now" matter? | 29 Feb; 31st in a 30-day month; user changes time zone; device clock wrong |
| **Repetition** | What if the action runs twice, fast, or is undone? | Double-tap submit; back button after submit; undo then redo |
| **Permissions** | Who must not be able to do this? | Viewer vs editor; logged out; expired session |
| **Devices and platforms** | Does it behave the same everywhere it runs? | Small phone; landscape; slow network; offline then back online |
| **Failure** | What if something it depends on fails? | Save fails halfway; notification service down; timeout |
| **Scale** | What if there are many of them? | 1,000 items; long lists; many people at once |
| **Accessibility** | Can everyone use it? | Keyboard only; screen reader labels; colour not the only signal |
| **Navigation** | What if the user goes back, refreshes or opens a link directly? | Back mid-flow; refresh on step 3; expired link |
| **Screen states** | Is every state designed and shown? | Loading; empty; error with retry; success |
| **Security basics** | Can data leak or be reached by the wrong person? | ID in the URL changed; `<script>` typed in a name; personal data unmasked |
| **Data** | Is what was entered what gets saved and shown later? | Summary page; confirmation email; PDF |