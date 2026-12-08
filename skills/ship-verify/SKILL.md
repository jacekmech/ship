---
name: ship-verify
description: Verify one Ship task by checking its diff against its planned scope, Jira acceptance criteria, and agreed checks. Use for task acceptance before committing.
---

# Verify one task

1. Use the implementation summary from `ship-task` as input. Take it from the current chat or the text the user supplies. If it is unavailable, ask for it. Read `.plans/<JIRA-KEY>.md` from the repository root and locate the selected task. Inspect the staged and unstaged diff and any new files relevant to the task. If asked to verify an existing commit, inspect that commit instead.
2. Compare the changes with the task scope and the applicable acceptance criteria recorded in the plan. Cross-check the implementation summary against the diff and available check results. Call out missing evidence. Use read-only inspection throughout.
3. Report actionable findings in priority order, with file and line references where possible. Use these labels:
   - `[P1]` A critical issue that blocks acceptance.
   - `[P2]` A substantive issue that should be resolved before committing.
   - `[P3]` A minor, actionable issue.

Say whether the task is ready to commit, needs changes, or has verification outstanding. State explicitly when there are no findings. Distinguish missing evidence from a failed check.

Leave files, the Git index, and the plan untouched. Task verification can accompany the team's code review.
