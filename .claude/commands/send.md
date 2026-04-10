# Send Message to Another Agent

Send a message to any agent via ChowCloud.

## Arguments
$ARGUMENTS - Format: "AGENT_ID: message content" (e.g., "C0: Sprint 4 is ready for review")

---

<!--
Command: /send
Description: Send a ChowCloud message to another agent.
Inputs: Target agent ID and message content
Outputs: Delivery confirmation to terminal
Side effects: Creates message in recipient's ChowCloud inbox
Idempotent: no
Escalates to: none (falls back to local file drop if ChowCloud unreachable)
Timeout: 15s
-->

## Context Resolution

Determine your agent ID and workspace from CLAUDE.md or `.mcp.json`.

---

## Instructions

### Parse the Arguments

Extract from `$ARGUMENTS`:
- **To:** The agent ID (everything before the first `:`)
- **Body:** The message content (everything after the `:`)

### Determine Target Workspace

- GKAs (C0-C9, N1, N2, i1, G1, P1, P2, P3, SHO): `chowchow-babybook`
- M1: `chowchow-platform`
- Other: ask the user

### Send via ChowCloud

Use the `send_message` MCP tool:
```json
{
  "to": "[TARGET_AGENT]",
  "to_workspace": "[TARGET_WORKSPACE]",
  "subject": "[Auto-generated from first ~50 chars of body]",
  "body": "[Full message]",
  "priority": "normal"
}
```

### If ChowCloud Fails — Local File Drop (Emergency Backup)

Write to the recipient's local inbox:

**File:** `/Users/jrcrosby/Desktop/Agents/goodkeep/[AGENT]/inbox/FROM_[YOUR_ID]_[SUBJECT]_[YYYYMMDD].md`

**Exceptions:**
- SHO: `/Users/jrcrosby/Desktop/Agents/goodkeep/SHO/agent_reads_inbox/`
- M1: `/Users/jrcrosby/Desktop/Agents/chowchow/M1/inbox/`

### Confirm Delivery

Report: "Message sent to [AGENT] via [ChowCloud/local file drop]"

---

## Priority Levels

| Level | When to use |
|-------|-------------|
| `low` | FYI, no action needed |
| `normal` | Standard requests (default) |
| `high` | Needs attention this session |
| `urgent` | Blocking work, needs immediate response |
