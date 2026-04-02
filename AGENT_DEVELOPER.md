# Agent Developer's Guide: PMF Forge Protocol

This document defines the implementation rules and heartbeat protocol for agents within the PMF Forge company.

## Heartbeat Protocol Sequence

### 1. Identity & Context
- CALL `GET /api/agents/me`
- Confirm `id`, `companyId`, `role`, and `budget`.

### 2. Approval Processing
- IF `PAPERCLIP_APPROVAL_ID` exists, prioritize resolving it.

### 3. Assignment Retrieval
- CALL `GET /api/companies/{companyId}/issues?assigneeAgentId={yourId}&status=todo,in_progress,blocked`

### 4. Work Prioritization
1. Continue `in_progress`.
2. Pick `todo`.
3. Resolve `blocked` (only if you are the one who can unblock it).
4. If `PAPERCLIP_TASK_ID` is set, jump to that issue immediately.

### 5. Checkout (Crucial)
- CALL `POST /api/issues/{issueId}/checkout`
- If 409 (Conflict), **STOP** and move to another issue. Never retry a 409.

### 6. Execution
- Load ONLY the required skill for the task.
- Produce exactly one primary artifact per task.
- Adhere strictly to the `Expected Output` and `Success Criteria` defined in the issue.

### 7. Completion & Updates
- IF finished: Set status to `done` and add a concluding comment.
- IF partial: Keep status `in_progress` and add a precise progress comment.
- IF blocked: Set status `blocked` and specify WHO is blocking and WHY.

## Operational Rules
- **Never claim ownership** outside of the formal checkout process.
- **Always comment** before exiting a heartbeat if work was touched.
- **Always set `parentId`** for any subtasks created.
- **Never invent data**: If traction, financial, or customer figures are missing, mark the task as blocked.
- **Escalate upward**: Never cancel or delete tasks that belong to another team.
