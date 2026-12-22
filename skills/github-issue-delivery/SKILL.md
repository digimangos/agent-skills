---
name: github-issue-delivery
description: Implement ready GitHub issues and review or merge their pull requests. Use when picking up a Task, opening or updating its pull request, handling review feedback, or merging.
---

1. Start from a ready, scoped issue. Do not start a Task labelled `awaiting-clarification`, or one blocked by such a Task. Check blockers and active PRs. Use [planning](../github-backlog-planning/SKILL.md) for untracked work. For code context, follow the backlog repository's `AGENTS.md` to locate the right checkout, and read that repository's own guidance before changing it.
2. Branch and open a linked PR. Use `Closes #N` only when all criteria are met; otherwise use `Refs #N`. When the issue lives in another repository, qualify it: `Closes <owner>/<repo>#N`. Include acceptance evidence, boundary/failure tests, and unrun checks. File new scope separately.
3. Leave GitHub Copilot review requests and re-requests to GitHub rulesets; do not make them manually. Read the full summary of any review and all paginated threads. Verify that required reviews cover the exact head SHA.
4. Fix valid findings or rebut them with evidence in-thread. For separate work, link an issue and explain why it does not block merge. Resolve addressed threads and confirm any required reviews are current after changes.
5. Independently validate the criteria. Merge only the verified head SHA with green hosted PR checks and required approvals; push-only runs do not substitute. Use a head-match guard. Confirm merge and intended issue closure.
