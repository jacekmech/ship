---
name: ship-plan
description: Turn a Jira ticket and its technical design into a local Ship plan with ordered, commit-sized tasks. Use when asked to create or revise a Ship plan.
---

# Plan a ticket

1. Identify the Jira key. Read the ticket and technical design from the user's input or an available Jira connector. If the connector can't retrieve the ticket, ask for the relevant content. Inspect the repository guidance and affected code to make the tasks actionable.
2. Resolve questions that materially affect the design, scope, or task order with the user. Break the work into tasks with stable IDs such as `T1` and `T2`. Each task should produce a coherent commit and have a concrete way to verify it. Carry over ticket acceptance criteria and relevant design constraints.
3. Present the complete proposed checklist in chat and ask for approval to save it. Discuss revisions and show the updated checklist before asking again. Keep the proposal in chat until the user approves it.
4. Save the approved plan at `.plans/<JIRA-KEY>.md` relative to the repository root. Check that the path is ignored and untracked with Git. If local setup is missing, show the proposed plan and tell the user to add `/.plans/` to the file printed by `git rev-parse --git-path info/exclude` before saving. For a revision, preserve completed task IDs and commit hashes, and preserve the IDs of pending tasks that still represent the same work.
5. Report where the plan was saved. The user selects a task separately.

Use this structure, with one Markdown checkbox per task. Include dependencies when they affect sequencing.

```markdown
# PROJ-123 — Ticket title

Jira: PROJ-123
Goal: <desired behavior>
Acceptance criteria: <observable outcomes from the ticket>
Design constraints: <decisions the implementer needs>

- [ ] **T1 — Task title**
  - Scope: <change and intended result>
  - Verification: <checks and expected outcomes>
```

Mark completed tasks with `[x]` and add a nested `Commit` line with the Git hash.
