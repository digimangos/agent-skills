# Contributing

Use the issue templates for a bug or proposal. Don't include real credentials, private repository names or private issue contents. Use a branch and open a pull request.

Each skill is a folder under `skills/` with a `SKILL.md` that follows the [Agent Skills](https://agentskills.io) format. The folder name and the `name` in the frontmatter must match. When you change a skill:

- Keep it free of any one organisation's names, people, milestones or repositories. Read those from the consuming repository instead, such as its `AGENTS.md` or Actions variables.
- Link to other skills with relative paths such as `../github-issue-delivery/SKILL.md`, and update those links if you rename or move a skill.
- Write the `description` so an agent can tell when to use the skill.

Check the package with [APM](https://microsoft.github.io/apm/) before opening a pull request:

```sh
apm audit
cd "$(mktemp -d)" && git init -q && apm install /path/to/agent-skills --target copilot
```

The second command should deploy every skill into `.agents/skills/`. Then try the changed skill with an agent on a throwaway issue.

Releases are tagged `vMAJOR.MINOR.PATCH`, and the `version` in `apm.yml` matches the tag. Renaming or removing a skill is a major change, because consumers pin skills by path.
