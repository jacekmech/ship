---
name: ship-task
description: Implement one selected task from a local Ship plan, or commit that task after explicit approval and record its hash. Use with a Jira key and task ID.
---

# Implement or commit one task

Read `.plans/<JIRA-KEY>.md` from the repository root and locate the selected task. If the task is unspecified or ambiguous, ask which ID to use. Check dependencies and the current Git state before editing. If unrelated edits overlap the task and you can't preserve them safely, surface the conflict.

## Propose and implement

Explain in plain language what will happen, why, and how you'll verify it. Identify any material decision the user needs to make. Discuss revisions and ask for an explicit go-ahead on the resulting proposal. Begin edits only after the user approves that proposal.

Implement the selected task and run its agreed checks and any relevant checks required by repository guidance. Hand off a copyable Markdown task summary for `ship-verify` with:

- Jira key and task ID.
- What changed and where to find it.
- Checks that ran and their results, including any checks still outstanding.
- Deviations from the proposal and unresolved items.
- The proposed commit message.

Stop for verification and review. Execution approval covers implementation. Ask for explicit approval of the proposed commit separately.

## Commit

For an explicitly authorized commit, confirm the diff still matches the reviewed changes and ensure the commit contains only the selected task's changes. Preserve unrelated staged work. If the diff changed materially since review, show the changes and obtain approval for the updated diff. After Git confirms the commit, mark the task `[x]` and add its hash on a nested `Commit` line in the local plan and report the hash. Leave the local plan out of the commit. If saving the status fails after committing, report the existing hash so the plan can be reconciled without creating a second commit.

Wait for the user to select another task.
