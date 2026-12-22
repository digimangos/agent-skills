---
name: github-backlog-planning
description: Capture requirements and plan or triage work in GitHub Issues and Projects, using a User Story > Task hierarchy. Use when filing, splitting, prioritising or triaging backlog work.
---

- GitHub Issues are the backlog; GitHub Projects track priority, status, and ownership. No parallel backlog. No scoped issue, no development.
- Use a two-level issue model only: User Story > Task. Do not create epics or other intermediary issue types.
- Search before filing. Represent each distinct requirement, defect, or maintenance outcome as a User Story, including discoveries during PRs. Capture the affected user or maintainer, the value or problem, testable acceptance criteria, and validation evidence. Discussion alone is not implementation scope.
- File Stories and Tasks in the backlog repository. When a Home repository's `AGENTS.md` names one, use it even for work in another repository.
- Before filing a new User Story, confirm its milestone with the user unless they already specified it or the repository has no milestones (`gh api repos/{owner}/{repo}/milestones`). Recommend the earliest open milestone; offer a later one for work that can wait. Set the agreed milestone on the issue.
- Draft and revise User Story acceptance criteria using the [shared acceptance criteria format](../issue-clarification/SKILL.md#user-story-acceptance-criteria): a plain-English Given/When/Then checklist with observable outcomes. Use this format from the first draft rather than waiting for the clarification workflow to rewrite it.
- Create a User Story with the `[Story] ` title prefix, following `.github/ISSUE_TEMPLATE/user_story.yml` when the repository has one. Set the issue type to Story (`gh issue create --type Story`) when the organization has that type; otherwise leave the type unset and rely on the prefix.
- Start clarification the way the repository's clarification workflow expects; check its `issues` triggers under `.github/workflows/`. If it runs when a Story is opened, creating the Story is enough. If it runs when the `awaiting-clarification` label is added, add the label as a separate step after creating the issue (`gh issue edit <number> --add-label awaiting-clarification`). Never add `ready-for-planning` yourself: only clarification adds it, once the story's requirements are clear.
- Create bounded Task issues as native sub-issues of their User Story, with the `[Task] ` title prefix and the Task issue type where available. Verify that every Task has exactly one User Story parent through its native sub-issue link. Add both levels to the relevant Project.
- Split a story into Tasks by component or contract when they can be independently tested and reviewed. Keep deliverables bounded; avoid overlapping edits and duplicate assignments. Use native `blocked by` links between dependent Tasks and reflect blockers in the Project. Split out ready work without dropping real dependencies.
- Close a User Story only when its required Tasks and acceptance evidence are complete.

See [delivery](../github-issue-delivery/SKILL.md). For code context and architecture decisions, follow the backlog repository's `AGENTS.md`.
