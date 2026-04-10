# ChowChow Agent Template

The canonical template for spinning up new agents in the ChowChow ecosystem.

**This is not a "copy and edit" template.** It's a specification — every file has a purpose, every section is intentional. New agents should be modeled after this structure, not freestyle'd.

## Quick Start

1. Copy this template to your new agent's workspace
2. Edit `agent.yaml` — this is the source of truth for your agent's identity
3. Edit `CLAUDE.md` — customize the role-specific sections
4. Configure `.mcp.json` with correct workspace and agent ID
5. Run `/verify` to confirm everything is wired up
6. Run `/start` to begin your first session

## Directory Structure

```
AGENT_ID/
├── agent.yaml                 # Machine-readable manifest (source of truth)
├── CLAUDE.md                  # Model-facing operating instructions
├── RUNBOOK.md                 # Human-facing operational guide
├── .mcp.json                  # MCP server configuration
├── .claude/
│   └── commands/              # Slash commands
│       ├── start.md           # Session start protocol
│       ├── read.md            # Check inbox
│       ├── send.md            # Send message to agent
│       ├── rehydrate.md       # Save state for handoff
│       ├── verify.md          # Health check / smoke test
│       ├── chore.md           # Pick up team task
│       └── new-chore.md       # Create team task
├── schemas/
│   ├── message-envelope.json  # Standard message format
│   └── state.schema.json      # State file validation
├── state/
│   ├── health.json            # Agent health status
│   └── session_state.json     # Current work context
├── inbox/
│   └── read/                  # Processed messages
├── staff/                     # Subagent configs
├── templates/                 # Role-specific templates
├── scripts/
│   └── validate-agent         # Validation script
└── AGENT_ID_REHYDRATION.md    # Session continuity doc
```

## File Purposes

| File | Audience | Purpose |
|------|----------|---------|
| `agent.yaml` | Platform/CI | Machine-readable identity, capabilities, boundaries |
| `CLAUDE.md` | The model | Operating instructions — what to do, what not to do |
| `RUNBOOK.md` | Humans | How to operate, debug, and maintain this agent |
| `.mcp.json` | Claude Code | Tool access configuration |
| `*_REHYDRATION.md` | The model | Session continuity across context resets |
| `state/health.json` | Platform | Current health status for monitoring |

## Principles

1. **`agent.yaml` is the source of truth** — CLAUDE.md documents it, `.mcp.json` implements it
2. **Separate startup context from always-in-context** — CLAUDE.md should be as small as possible
3. **Commands are contracts** — every command documents inputs, outputs, and side effects
4. **State is structured** — JSON for machine-readable state, markdown for human-readable context
5. **Health is observable** — every agent can report its own status

## Slash Command Contract

Every command in `.claude/commands/` should include:

```
Command: /command-name
Description: One sentence.
Inputs: [list or "none"]
Outputs: [files written, messages sent, APIs called]
Side effects: [yes/no — describe if yes]
Idempotent: [yes/no]
Escalates to: [agent or "JR"]
Timeout: [expected max duration]
```

## Validation

Run the validation script to check an agent workspace:

```bash
./scripts/validate-agent /path/to/agent/workspace
```

This checks: required files exist, agent.yaml is valid, CLAUDE.md has required sections, .mcp.json is configured, state files are well-formed.
