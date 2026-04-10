# Session Start

Begin every session with this protocol. Same steps, same order, every time.

---

<!--
Command: /start
Description: Initialize session with full context recovery.
Inputs: none
Outputs: Status report to terminal
Side effects: Marks inbox messages as read
Idempotent: yes
Escalates to: none
Timeout: 60s
-->

## Context Resolution

**Before doing anything else:** Determine your agent ID and workspace from your CLAUDE.md or `.mcp.json` `CHOWCHOW_WORKSPACE` env var.

---

## Step 1: Load Rehydration Doc

Look for `[AGENT]_REHYDRATION.md` in your workspace root.

- If found: **read it first.** This is your primary context — it tells you what you were doing, what to do next, and what to search for.
- If not found: this is either a fresh start or the doc was already consumed. Proceed to Step 2.
- **Delete any bare `REHYDRATION.md`** (without agent prefix) — it's stale from an old naming convention.

---

## Step 2: Check Inbox

### ChowCloud Inbox (primary)
Use the `check_inbox` MCP tool with your workspace.

Process any messages. These are from other agents or JR.

### Local Inbox (backup)
Check your workspace inbox folder for `.md` files not in `read/`. Move processed files to `read/`.

---

## Step 3: Run Recommended Searches

If your rehydration doc had a **"Recommended Searches"** section, run those queries now:
```
/recall [query from rehydration doc]
```

This recovers the full context that the rehydration doc intentionally left out.

---

## Step 4: Check Today's Activity

```
/today
```

See what happened across the team since your last session.

---

## Step 5: Report Ready

Output a brief status:

```
[AGENT_ID] Online | [Role]

Situation: [from rehydration doc or fresh start]
Next Action: [what you're about to do]
Inbox: [N messages / none]
Recovery: [loaded rehydration + N searches / fresh start]

Ready.
```

---

## Rules

- **Always run all 5 steps.** Don't skip ChowCloud checks even if you have a rehydration doc.
- **Don't read files listed in Key Files yet** — wait until you actually need them for your next action. Loading them all at startup wastes context.
- **If ChowCloud is unreachable**, proceed with rehydration doc + local state only. Note the gap in your status report.
- **Keep startup lean.** The goal is to know what to do, not to reload everything you've ever done.
