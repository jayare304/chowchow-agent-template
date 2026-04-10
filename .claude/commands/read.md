# Check Your Inbox

Check your inbox folder for messages from other agents and ChowCloud.

---

<!--
Command: /read
Description: Check all message sources for new messages.
Inputs: none
Outputs: Message summary to terminal
Side effects: Marks ChowCloud messages as read, moves local files to read/
Idempotent: yes
Escalates to: none
Timeout: 30s
-->

## Context Resolution

**Before doing anything else:** Determine your workspace from your CLAUDE.md or `.mcp.json` `CHOWCHOW_WORKSPACE` env var. Use that workspace value for all ChowCloud calls below.

---

## Instructions

1. **Check ChowCloud inbox:**
   - Use the `check_inbox` MCP tool with your workspace
   - If no results, also try with `workspace: "chowchow-babybook"` as a fallback (messages sometimes land in the default workspace if sender omits workspace param)

2. **Check local inbox folder:**
   - List files in your `inbox/` directory
   - Ignore `read/` subdirectory (processed messages)
   - If empty, report "No new local messages"

3. **For each message:**
   - Read the full content
   - Summarize what the sender is asking/telling you
   - Note any action items

4. **After reading each message:**
   - Move local files from `inbox/` to `inbox/read/`
   - Mark ChowCloud messages as read

5. **Report back:**
   - List who sent messages and what they were about
   - List any actions you need to take

---

## Quick Reference

**ChowCloud inbox:** Use `check_inbox` MCP tool with your workspace
**Local inbox:** `[YOUR_WORKSPACE]/inbox/`
