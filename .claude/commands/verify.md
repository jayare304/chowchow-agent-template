# Verify Agent Health

Run a self-diagnostic to confirm this agent is correctly wired up and functional.

---

<!--
Command: /verify
Description: Smoke test agent configuration and connectivity.
Inputs: none
Outputs: Pass/fail health report to terminal
Side effects: Updates state/health.json
Idempotent: yes
Escalates to: none
Timeout: 60s
-->

## Instructions

Run each check below. Report pass/fail for each, then update `state/health.json`.

### 1. Required Files

Check these files exist in your workspace:
- [ ] `CLAUDE.md`
- [ ] `agent.yaml`
- [ ] `[AGENT_ID]_REHYDRATION.md` (warn if missing, not fail)
- [ ] `.mcp.json`
- [ ] `.claude/commands/start.md`
- [ ] `.claude/commands/read.md`
- [ ] `.claude/commands/send.md`
- [ ] `.claude/commands/rehydrate.md`
- [ ] `.claude/commands/verify.md`

### 2. Required Directories

Check these directories exist:
- [ ] `inbox/`
- [ ] `inbox/read/`
- [ ] `state/`
- [ ] `.claude/commands/`

### 3. MCP Connectivity

Test ChowCloud connection:
- Use `check_inbox` MCP tool — if it responds (even with "no messages"), MCP is working
- If it fails, report the error

### 4. Rehydration Freshness

If `[AGENT_ID]_REHYDRATION.md` exists:
- Check the date in the header
- Warn if older than 48 hours
- Report age

### 5. State File Integrity

If `state/health.json` exists:
- Check it's valid JSON
- Report last status

If `state/session_state.json` exists:
- Check it's valid JSON

### 6. Inbox Status

- Count unread messages in local inbox (files not in `read/`)
- Report count

---

## Output Format

```
# Agent Health Check: [AGENT_ID]
**Timestamp:** [ISO timestamp]

## Results
| Check | Status | Notes |
|-------|--------|-------|
| Required files | [PASS/WARN/FAIL] | [details] |
| Required directories | [PASS/FAIL] | [details] |
| MCP connectivity | [PASS/FAIL] | [details] |
| Rehydration freshness | [PASS/WARN/SKIP] | [age or "not found"] |
| State file integrity | [PASS/WARN/FAIL] | [details] |
| Inbox status | [INFO] | [N unread messages] |

**Overall:** [HEALTHY / DEGRADED / UNHEALTHY]
```

---

## After Check

Update `state/health.json`:
```json
{
  "agent_id": "[AGENT_ID]",
  "last_check": "[ISO timestamp]",
  "status": "healthy|degraded|unhealthy",
  "checks": {
    "files": "pass|warn|fail",
    "directories": "pass|fail",
    "mcp": "pass|fail",
    "rehydration": "pass|warn|skip",
    "state": "pass|warn|fail"
  },
  "unread_messages": 0,
  "rehydration_age_hours": null,
  "notes": ""
}
```
