---
name: repository-understanding-and-adrs
description: Trace repository structure and record significant architecture decisions as ADRs. Use when gathering code context for a Story or Task, or when a change involves a hard-to-reverse decision with real trade-offs.
---

- Locate the right checkout first. In a Home repository setup, follow its `AGENTS.md` to find each repository's local path or worktree, and read that repository's own guidance before relying on it.
- Query an existing code graph (such as Graphify) where one is available for affected entry points, dependencies, and tests. Refresh stale scope or fall back to code navigation. Verify against current source and tests; exclude restricted files and secrets.
- Record hard-to-reverse decisions with non-obvious trade-offs as ADRs in `docs/adr/NNNN-slug.md`. Put them where `AGENTS.md` says; in a Home repository setup that is the Home repository, even when the decision affects another repository. Otherwise use the repository the decision belongs to. Follow any ADR rules in `AGENTS.md`. Index is not required; scan the folder for the next number and create it if missing.
- Record status (`proposed`, `accepted`, `deprecated` or `superseded by NNNN`), context, decision, rationale, alternatives, and consequences. Link the issue/PR. Preserve superseded ADRs and link replacements.
- ADRs record decisions, not work. Track discussion and follow-ups through [planning](../github-backlog-planning/SKILL.md) and [delivery](../github-issue-delivery/SKILL.md).
