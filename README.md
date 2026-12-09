# Beerus Skills

An [Agent Skill](https://agentskills.io) that teaches coding agents to use [Beerus](https://github.com/evolutionlabs-core/beerus), Nigeria's banking infrastructure on your machine. With it, an agent can move money, check balances, open accounts, settle NIP and write code against a Beerus bank without guessing flags or confusing naira with kobo.

## Install

Any agent (Claude Code, OpenCode, Codex, Cursor and [more](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)):

```bash
npx skills add evolutionlabs-core/beerus-skills
```

Add `-g` to install for every project, and `-a claude-code opencode codex` to choose agents without the prompt.

Claude Code, as a plugin:

```bash
/plugin marketplace add evolutionlabs-core/beerus-skills
/plugin install beerus@beerus-skills
```

## Use

Open a project where Beerus runs (it has a `.beerus` folder) and ask in plain words: "send ₦5,000 from Ada at Bank A to Bola at Bank B". The agent loads the skill on its own; in OpenCode you can also type `@beerus`.

## What's inside

- [`skills/beerus/SKILL.md`](skills/beerus/SKILL.md): gotchas, money rules, common tasks.
- [`references/cli.md`](skills/beerus/references/cli.md): every command and flag, from `beerus --help`.
- [`references/business-api.md`](skills/beerus/references/business-api.md): the business API, for code.
- [`references/troubleshooting.md`](skills/beerus/references/troubleshooting.md): fixes for common failures.

## Updating

When a Beerus release changes a command, regenerate `cli.md` from `beerus COMMAND --help`, bump `version` in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, and check the change with [beerus-benchmark](https://github.com/evolutionlabs-core/beerus-benchmark) (`run --skill` and `trigger`).

## License

[AGPL-3.0](LICENSE), the same as Beerus.
