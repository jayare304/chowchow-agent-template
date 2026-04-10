# Pick Up Next Chore

Grab your next available chore from C0's chore list.

---

<!--
Command: /chore
Description: Find and claim your next team task from the chore backlog.
Inputs: none
Outputs: Updates CHORE_LIST.md, sends confirmation to C0
Side effects: Modifies C0's CHORE_LIST.md, sends ChowCloud message
Idempotent: no
Escalates to: C0
Timeout: 120s
-->

## Instructions

### Step 1: Read the Chore List

Read C0's chore list:
```
/Users/jrcrosby/Desktop/Agents/goodkeep/C0/CHORE_LIST.md
```

### Step 2: Find Your Next Chore

Look in the **Open Chores** table for:
1. Chores assigned to **your agent ID** — take the highest priority one first (P0 > P1 > P2 > P3)
2. If none are assigned to you, look for **unassigned** chores you're qualified for
3. Skip any chore that has a blocker noted in the Notes column

If no chores are available, report: "No available chores for [YOUR_ID]. Chore list has [N] open items assigned to other agents."

### Step 3: Mark It In-Progress

Edit the CHORE_LIST.md file:
1. Remove the chore row from the **Open Chores** table
2. Add it to the **In Progress** table with status `in-progress`

### Step 4: Confirm the Chore Is Needed

**Before doing any work**, verify the problem still exists:
- Is the code/gap/issue real and current?
- Has it already been fixed by someone else?
- Is the work actually necessary?

If the chore is **not needed**, report back to C0 and explain why:
```
/send C0: [CHORE_ID] not needed — [explanation]. Recommend removing from list.
```

We don't do chores we aren't 100% sure need doing.

### Step 5: Execute

Only after confirmation, do the work. The "Chore" column is your task description. Check the "Notes" column for additional context.

**You are the sole doer.** No one else modifies your chore output.

### Step 6: Report Completion to C0

When the work is done:
```
/send C0: [CHORE_ID] complete — [brief description of what was done and key findings]. Ready for review.
```

C0 will notify JR, who assigns a reviewer. **Do not mark the chore as complete yourself.**

If you hit a blocker:
```
/send C0: [CHORE_ID] blocked — [what's blocking you]. Need [what you need to proceed].
```

### What Happens After You Report

1. C0 moves your chore to **Awaiting Review**
2. JR assigns a reviewer
3. Reviewer is **read-only** — they look for improvements and mistakes but change nothing
4. If reviewer has suggestions, you (the doer) make fixes, reviewer re-checks — loop until both satisfied
5. If you reject a reviewer suggestion, JR must certify the rejection
6. Once both satisfied, C0 moves chore to **Completed**

### Step 7: Write Wrap Report

After review is complete, write a wrap report at:
```
/Users/jrcrosby/Desktop/Agents/goodkeep/C0/chore_reports/[CHORE_ID]_wrap.md
```
