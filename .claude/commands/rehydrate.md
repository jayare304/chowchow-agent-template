# Rehydrate

Save your state for a clean session handoff. After this, JR will `/clear` and your next session starts from zero.

**Write for a stranger who only has your CLAUDE.md and access to ChowCloud.** The next session has never seen your conversation. It doesn't know what project you're on, what sprint you're in, or what you were building. Tell it.

---

<!--
Command: /rehydrate
Description: Save session state for context continuity across resets.
Inputs: none (derives from current session context)
Outputs: Writes AGENT_ID_REHYDRATION.md to workspace root
Side effects: Overwrites previous rehydration doc
Idempotent: yes (idempotent within same session)
Escalates to: none
Timeout: 30s
-->

## Instructions

1. **Check git status** (if applicable)
2. **Write `[AGENT]_REHYDRATION.md`** in your workspace root using the format below — **always overwrite**, never append
3. **Delete any old `REHYDRATION.md`** (no prefix) if one exists — only `[AGENT]_REHYDRATION.md` should remain
4. **Confirm:** "Rehydration saved. Next session: [first action]"

---

## What Goes Here vs. ChowCloud

| In the rehydration doc | Left to ChowCloud |
|------------------------|--------------------|
| What project/feature you're building | Full conversation history |
| Where it is in the plan (what's done, what's next) | Past sessions' details |
| The next concrete action | Resolved issues |
| Key file paths (plans, code, configs) | File contents |
| Active blockers | Everything else |
| Targeted search queries for recovery | |

**The rule:** If the next session can find it with `/recall`, don't put it in the doc. But it MUST know *what to search for* and *what it's working on*.

---

## Rehydration Document Format

```markdown
# [AGENT] Rehydration - [Date]

## Project
What are we building? Name the project/feature, what it does, and where the plan lives.
- Project: [name]
- Plan: [path to PRD, sprint plan, or spec]
- Current phase: [e.g., "Sprint 3 complete, Sprint 4 up next"]

## Next Action
The exact first thing the next session should do. Not "check inbox" — the real work.
Be specific: a file to read, a feature to build, a PR to create, a test to run.

## Situation
What just happened? Two or three bullets max. Only include what affects the next action.
- [what was completed or changed this session]
- [anything the next session needs to know about current state]

## Blockers
Anything waiting on someone else or unresolved. Skip if none.
- [blocker]: waiting on [who/what]

## Key Decisions
Decisions made this session that the next session must respect. Skip if none.
- [decision]

## Key Files
Paths the next session will need. Include planning docs, not just code.
- /path/to/plan/or/spec.md
- /path/to/code/being/worked/on.ts

## Git Status
- Branch: [branch name]
- State: [clean / uncommitted changes / description]

## Recommended Searches
Targeted ChowCloud queries to recover full context. Be specific.
- `/recall [specific query]` — [what this recovers]
- `/recall [specific query]` — [what this recovers]
```

---

## Rules

- **Always overwrite** — each `/rehydrate` replaces the previous doc entirely
- **Keep it short** — if the doc exceeds ~80 lines, you're putting too much in it
- **File name is `[AGENT]_REHYDRATION.md`** — e.g., `C0_REHYDRATION.md`, `C2_REHYDRATION.md`
- **No narrative** — bullets and short phrases, not paragraphs
- **Paths are gold** — listing the right files is more valuable than summarizing them
- **Forward over backward** — what's NEXT matters more than what just happened
