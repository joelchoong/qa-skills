# QA skills

Claude skills for QA: paste a Jira card and a link, get a readable test plan to approve, a browser run with screenshots, and a results file with the reason for every Pass, Fail or Blocked.

| Plugin | What's in it |
|---|---|
| `qa-workflow` | `qa-test-plan` (main workflow), `nexus-qa-testing` (test plan), `qa-browser-tester` (browser run), `flowchart` |

These skills are generic. If your team has its own project plugin (its QA setup, domain checks, brand), install it alongside; the generic skills pick it up.

## Install

**Claude Cowork, or chat on claude.ai and the desktop app**
1. Open **Customize → Plugins → Add → Add marketplace**.
2. Enter `joelchoong/qa-skills` (or `https://github.com/joelchoong/qa-skills`).
3. Install **qa-workflow**.

The repo is public, so no GitHub account is needed. On a Team or Enterprise account, your admin may need to allow this marketplace first.

**Claude Code**
```
/plugin marketplace add joelchoong/qa-skills
/plugin install qa-workflow@joelchoong-qa-skills
```

## Updates

Refresh the marketplace (`/plugin marketplace update joelchoong-qa-skills` in Claude Code, or refresh in the app) to get new versions. See `CHANGELOG.md` for what changed.

## Before you start
- Use the Claude desktop app, so tests can run in the built-in browser.
- Connect a folder for results (runs are saved in `qa-runs/`).
- For design checks, connect the Figma connector (through your project plugin, if your company's Figma is involved).

Your runs and results stay in your own folder. Nothing is sent back to this repo.

## Feedback
Open an issue in this repo: what you ran, what went wrong, a screenshot if useful.
