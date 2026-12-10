# QA workflow

Paste a Jira card (and a link) and Claude plans the tests, waits for your approval, runs them in the browser with screenshots, and reports each test as Pass, Fail or Blocked with the reason.

## Skills
| Skill | What it does |
|---|---|
| `qa-test-plan` | The main workflow: ticket (+ design, code if any) → labelled test plan → your approval → run → results table and `results.xlsx` |
| `nexus-qa-testing` | Writes the test plan: one card per test, numbered steps and expected results |
| `qa-browser-tester` | Runs tests in the browser: screenshots per step, hides personal details, retries once before Fail |
| `flowchart` | Draws a process as a clean flowchart |

## How to use
1. Connect a folder in Cowork where runs should be saved (they go in `qa-runs/`).
2. Paste the Jira card and the link, e.g. "QA this ticket: <card> <link>".
3. Approve, change or drop tests in the plan. Claude then runs them, pausing before payment, declarations or personal details.
4. Say "continue the run" if a run stopped.

Project-specific checks and settings come from a separate project plugin, if your team has one.

## Assets
`assets/qa-check-overview.png` and `assets/qa-run-workflow.png`: the workflow images shown on the Read me tab of each results file.
