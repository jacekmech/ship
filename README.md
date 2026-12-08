# Ship

From Jira ticket to verified commits, one task at a time.

Ship is a set of three personal Codex skills. They turn an existing Jira design into a local Markdown plan and let you implement and verify one task at a time. Use them in regular Codex mode.

## Install the skills

Clone this repository and run these commands from the Ship checkout:

```bash
mkdir -p ~/.agents/skills
cp -R skills/ship-* ~/.agents/skills/
```

This installs the skills for your local user across repositories. To update them, pull the latest version of Ship and repeat the copy. Open Codex in a work repository and type `$ship-plan` to check that the skill is available. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Set up a work repository

From the work repository root:

1. Run `mkdir -p .plans`.
2. Run `git rev-parse --git-path info/exclude`. Open the file at the printed path and add `/.plans/` on its own line. This is Git's local exclude file for the repository.
3. Run `git check-ignore -v .plans/PROJ-123.md`. The output should identify the rule you just added. If Git already tracks a plan, the ignore rule alone won't untrack it.

## Work through a ticket

1. **Plan.** Run `$ship-plan PROJ-123`. If Codex can't read Jira through a connector, paste the ticket and its technical design. Discuss the scope and review the proposed checklist in chat. Once you approve it, Codex saves it to `.plans/PROJ-123.md`.
2. **Implement.** Run `$ship-task PROJ-123 T1`. Codex explains what it will change and how it will verify the work, then waits for your go-ahead. After implementation it gives you a task summary and proposes one commit.
3. **Verify.** Run `$ship-verify PROJ-123 T1` in the same checkout. Give it the implementation summary, or refer to the summary above if you're in the same chat. Codex checks the summary against the diff and the acceptance criteria, then reports any `[P1]`, `[P2]`, or `[P3]` findings without making changes. Run your team's code review at this point if it applies.
4. **Commit.** After reviewing the result, ask `$ship-task` to create the proposed T1 commit. Codex checks off the task and records the commit hash in the plan. Then choose the next task explicitly.

You can start a fresh Codex chat for any step. Use the same checkout and give it the Jira key and task ID. The plan holds the task scope and progress. When starting a fresh chat for verification, paste the task summary so the reviewer can check the reported results. Jira remains the source for requirements. If you move to another worktree, bring the local plan with you.
