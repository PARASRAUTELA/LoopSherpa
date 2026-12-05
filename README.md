# LoopSherpa

**Your guide through every custom interview loop—from first screen to summit.**

Keep the interview record in a Sheet you own, not in an AI conversation. Bring your own agent, change agents between rounds, and carry forward only the facts you reviewed. This repository is a lightweight, menu-driven Google Sheets starter—not a hosted service or the full Kanban application.

## Start in your own Drive

1. On desktop, create a **blank Google Sheet** in your own Drive. Leave General access set to **Restricted**. For personal searches, avoid employer-owned shared drives.
2. Open **Extensions → Apps Script**. Replace the placeholder in `Code.gs` with the complete contents of [Code.gs](./Code.gs) from this repository. Save, return to the Sheet and reload.
3. Open **LoopSherpa → Start here**. If prompted, review the Google permissions yourself. The script uses the current spreadsheet and its UI; it doesn't need access to Gmail or Outlook. No deployment, public endpoint, API key or shared token is required. If Workspace policy blocks Apps Script, consult your administrator rather than bypassing it.
4. Try the synthetic example below on a disposable Sheet. Once comfortable, install in your personal Sheet or make a fresh copy of your blank starter. Do not share a populated Sheet as a template.

## Seed from your own email

Choose the email-capable assistant you already trust. For Gmail, select a job-search label or particular threads. For Outlook or another provider, select a folder, date range or specific messages in the agent's own connector. Prefer read-only access. With no connector, paste just the relevant, redacted excerpts into the chat. **LoopSherpa does not connect to the mailbox.**

1. Choose **LoopSherpa → Seed / continue with an agent**. Review the generated brief, redact any sensitive fields, then copy it to your agent. Specify the mailbox scope, for example: *Only the interview threads I selected from the last 14 days. Flag uncertain dates instead of guessing.*
2. Ask the agent for the JSON object the brief describes. Review it against the messages; don't rely on agent-generated source notes as proof.
3. Select **LoopSherpa → Review and import JSON**. Paste JSON only (no triple backticks). Inspect every proposed row and select **Yes** only when correct. A successful first import creates `LoopSherpa Events` in this Sheet.
4. Next session, choose **Seed / continue** again. The brief now includes the current state per application and round. Use a fresh chat, the same agent, or another agent; narrow the email scope to new messages. Preserve application IDs and round names. The app does not poll mail or send messages automatically.

## First-run smoke test (synthetic)

```json
{"version":1,"events":[{"id":"example-engineer:invite-01","application":"example-engineer","company":"Example Co","round":"Architecture discussion","status":"Next","date":"2027-01-12","action":"Prepare a design walkthrough","source":"Synthetic invitation, Jan 4"}]}
```

- Cancel at preview: no event is appended. Repeat and confirm: one row appears. Import identical JSON again: no duplicate row. Regenerate the brief: the current round appears.
- To test a reschedule, use a **new** event ID, the same application and round, a revised date, and a source describing the correction. History keeps both rows; the next brief shows the new date. Changing data under an existing event ID should fail.
- On a second blank installation the first brief should contain no applications. This is the isolation check to run before distributing a copy link.

## Interchange contract, v1

The top-level object has `version: 1` and `events: []`. Each event needs `id`, `application`, `company`, `round`, `source` and at least one of `date`, `action` or `status`. All event values are strings. `application` is a stable ID for one role, not just a company name. `id` is a repeatable evidence/change ID; do not use raw email addresses or private meeting links. Status options are `Done`, `Next`, `Upcoming`, `Optional`, and `Cancelled`. Use local calendar dates (`YYYY-MM-DD`), not UTC timestamps. Omitting a field preserves it; `~clear` explicitly clears a date or action. Batches are limited to 25 events and 80,000 characters. Unexpected event fields and formula-like text are rejected.

The ledger is append-oriented; use a new correction event rather than editing old rows. The latest imported non-empty change for a round wins, so review late-arriving messages carefully. A repeated message with a *different* ID isn't automatically detected. Manual Sheet edits bypass import validation. Do not rename its headers.

## What is shared?

| Location | What lives there |
|---|---|
| This Git repository | Source, instructions and synthetic examples only. No real pipeline, deployment IDs, secrets or tokens. |
| Your Google Sheet | Your review-approved interview facts and event history, under your Drive sharing settings. The maintainer does not receive them. |
| Your chosen agent / email provider | Whatever you authorize its connector to read, and whatever you paste into the chat. Their retention policies apply. The generated brief includes your pipeline: redact before sharing. |

To distribute internally, install in an **empty** master Sheet, test a separate copy, and give people viewer access to the clean master with instructions to use **File → Make a copy**. Never give recipients edit access to a shared live pipeline. Copies do not automatically receive code updates: review Git changes and replace the bound script in each copy after making a backup. For support, use synthetic reproductions only.

Related project: [claude-sherpas](https://github.com/PARASRAUTELA/claude-sherpas). LoopSherpa itself does not depend on Claude or a particular mailbox provider.
