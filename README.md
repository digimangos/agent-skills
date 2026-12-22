# Agent skills

Skills for running a GitHub Issues backlog with coding agents: capture and plan work as User Stories and Tasks, clarify requirements in plain English, and deliver ready Tasks through reviewed pull requests. They follow the [Agent Skills](https://agentskills.io) format and work with GitHub Copilot, Codex, Claude Code and other agents that load `SKILL.md` files.

| Skill | Purpose |
| --- | --- |
| [github-backlog-planning](skills/github-backlog-planning/SKILL.md) | Capture requirements and plan or triage work in GitHub Issues and Projects |
| [github-issue-delivery](skills/github-issue-delivery/SKILL.md) | Implement ready issues and review or merge their pull requests |
| [github-issue-clarification](skills/github-issue-clarification/SKILL.md) | Turn an issue into a plain-English user story with testable acceptance criteria |
| [repository-understanding-and-adrs](skills/repository-understanding-and-adrs/SKILL.md) | Trace repository structure for code context and record architecture decisions |

The skills link to each other, so install them together.

## Install with APM

With [APM](https://microsoft.github.io/apm/) installed:

```sh
apm install digimangos/agent-skills
```

APM adds the package to `apm.yml`, records the resolved commit in `apm.lock.yaml`, and deploys each skill for the agents it detects: `.agents/skills/<name>/` for Copilot, Codex and most others, and `.claude/skills/<name>/` for Claude Code. Commit `apm.yml` and `apm.lock.yaml`; teammates run `apm install` to get the same versions. To install one skill, add `--skill <name>`.

Without APM, copy the folders under `skills/` into your project's `.agents/skills/`.

## Conventions the skills expect

- **Backlog repository:** Stories and Tasks live in one repository. In a Home repository setup, `AGENTS.md` names it and lists the other repositories.
- **Issue types:** `Story` and `Task` issue types where the organization has them, and `[Story] ` and `[Task] ` title prefixes either way. Tasks are native sub-issues of their Story.
- **Labels:** `awaiting-clarification`, `ready-for-planning` and `ready-for-implementation` track clarification and planning.
- **Technical contact:** the GitHub user named in `AGENTS.md` or the `TECHNICAL_CONTACT` Actions variable answers architectural questions.

The [agentic-planning-template](https://github.com/digimangos/agentic-planning-template) sets all of this up for a Home repository and installs these skills with APM.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md) for private reporting. Please follow the [code of conduct](CODE_OF_CONDUCT.md).

## License

Licensed under [ISC](LICENSE).
