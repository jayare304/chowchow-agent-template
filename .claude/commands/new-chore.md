# Create New Chore

Add a new chore to C0's team backlog.

## Arguments
$ARGUMENTS - The chore description (e.g., "Add input validation to photo upload endpoint")

---

<!--
Command: /new-chore
Description: Create a new team task in the chore backlog.
Inputs: Chore description text
Outputs: Updates CHORE_LIST.md, sends notification to C0
Side effects: Modifies C0's CHORE_LIST.md, sends ChowCloud message
Idempotent: no
Escalates to: C0
Timeout: 60s
-->

## Instructions

1. **Read the current chore list:**
   ```
   /Users/jrcrosby/Desktop/Agents/goodkeep/C0/CHORE_LIST.md
   ```

2. **Generate a chore ID** — use the next sequential ID (e.g., if last is CHR-047, use CHR-048)

3. **Add to Open Chores table** with:
   - ID: [generated]
   - Priority: P2 (default — C0 or JR will reprioritize)
   - Chore: [from $ARGUMENTS]
   - Assigned: [unassigned]
   - Notes: "Created by [YOUR_ID]"

4. **Notify C0:**
   ```
   /send C0: New chore added: [CHORE_ID] — [description]. Unassigned, P2 default.
   ```
