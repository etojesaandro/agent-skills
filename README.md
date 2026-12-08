# Agent Skills

Reusable skills for coding agents that support the Agent Skills `SKILL.md` format.

## Available skills

| Skill | Purpose |
| --- | --- |
| [`java-team-standards`](skills/java-team-standards/SKILL.md) | Java style, Elegant Objects design, and JVM testing conventions |
| [`jira-implementation`](skills/jira-implementation/SKILL.md) | End-to-end Jira issue implementation with scoped changes, verification, and independent review |

## Install with Skills CLI

Browse the repository interactively:

```bash
npx skills add etojesaandro/agent-skills
```

Install a specific skill globally:

```bash
npx skills add etojesaandro/agent-skills@java-team-standards -g -y
npx skills add etojesaandro/agent-skills@jira-implementation -g -y
```

List the skills discovered in this repository without installing them:

```bash
npx skills add etojesaandro/agent-skills --list
```

## Install with GitHub CLI

GitHub CLI 2.90.0 or later provides the `gh skill` commands in public preview:

```bash
gh skill preview etojesaandro/agent-skills java-team-standards
gh skill install etojesaandro/agent-skills java-team-standards
```

See the [GitHub agent-skills documentation](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) for host and scope options.

## Manual installation

Copy a directory from `skills/` into your project's `.agents/skills/` directory or your agent's
personal skills directory. Keep each `SKILL.md` inside its named skill directory.

Review any skill before installing it. Skills contain instructions that influence agent behavior.

## License

Released under the [MIT License](LICENSE).
