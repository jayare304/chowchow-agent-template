# AGENT_ID Runbook

Human-facing operational guide for managing this agent.

---

## Quick Reference

| Field | Value |
|-------|-------|
| Agent ID | AGENT_ID |
| Role | Role Title |
| Track | [strategic/execution/quality/specialist/coordination/operations/intelligence] |
| Risk Tier | [0-3] |
| Owner | JR |
| Escalation | C0 → JR |

---

## Starting a Session

1. Open terminal in agent workspace
2. Launch Claude Code: `claude`
3. Agent runs `/start` automatically (or prompt it)
4. Verify status output shows "Ready"

## Common Operations

### Check if Agent is Healthy
```
/verify
```
Returns pass/fail for: MCP connectivity, inbox access, state file integrity, rehydration freshness.

### Force Context Recovery
If agent seems confused or has stale context:
```
/context-reset
```

### Hand Off Mid-Session
When you need to end a session but work is in progress:
```
/rehydrate
```
Then `/clear` and start fresh — the rehydration doc carries context forward.

---

## Troubleshooting

### Agent Can't Reach ChowCloud
1. Check internet connectivity
2. Verify `CHOWCHOW_API_KEY` env var is set
3. Test: `curl -s https://chowchow-cloud.jayare304.workers.dev/health`
4. If down, agent falls back to local inbox — this is fine for short outages

### Agent Has Stale Context
1. Check `AGENT_ID_REHYDRATION.md` — is the date recent?
2. Run `/recall [current project]` to pull fresh context
3. If rehydration doc is >48h old, consider it unreliable

### Agent Doing Wrong Work
1. Check if it received a message routing it elsewhere
2. Review `AGENT_ID_REHYDRATION.md` — "Next Action" may be outdated
3. Redirect explicitly: "Stop current work. Your next task is [X]."

### MCP Server Not Connecting
1. Check `.mcp.json` — are paths correct?
2. Test MCP manually: `node /path/to/mcp-server/index.js`
3. Check that required env vars are set

---

## Incident Response

### Severity Levels

| Level | Description | Action |
|-------|-------------|--------|
| S0 | Agent causing data loss or security issue | Kill session immediately, notify JR |
| S1 | Agent stuck in loop or producing bad output | Restart session, check rehydration doc |
| S2 | Agent can't reach tools but otherwise functional | Note degraded state, continue with local tools |
| S3 | Minor issue, agent self-recoverable | Monitor, no intervention needed |

---

## Architecture

```
This Agent
    ↓ sends via /send
ChowCloud (messages, events, search)
    ↓ receives via /read
Other Agents
```

### Upstream Dependencies
- ChowCloud API (messaging, search, events)
- MCP servers configured in `.mcp.json`

### Downstream Dependents
- [List agents that depend on this agent's output]

---

## Change Management

### Updating CLAUDE.md
1. Make changes
2. Bump version in `agent.yaml`
3. Test with `/verify`
4. Note changes in commit message

### Updating Slash Commands
1. Edit command file in `.claude/commands/`
2. Test the command in a session
3. Update command contract header if inputs/outputs changed

### Updating MCP Config
1. Edit `.mcp.json`
2. Restart Claude Code session (MCP loads at startup)
3. Run `/verify` to confirm connectivity
