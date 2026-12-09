<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/evolutionlabs-core/beerus/main/web/brand/mark-dark.svg">
    <img src="https://raw.githubusercontent.com/evolutionlabs-core/beerus/main/web/brand/mark-light.svg" alt="Beerus" width="88">
  </picture>
</p>

# Beerus Skills

Beerus Skills teaches AI coding agents to use [Beerus](https://github.com/evolutionlabs-core/beerus), the local sandbox of Nigeria's banking system. With it, an agent can create banks, move money, settle transfers and build apps against Beerus without guessing commands or mixing up naira and kobo.

It works with Claude Code, OpenCode, Codex, Cursor and any agent that reads [Agent Skills](https://agentskills.io).

## Requirements

You need [Beerus](https://github.com/evolutionlabs-core/beerus#install) installed and Node.js 22.20 or later.

## Install

Install it for your agents. It asks which ones:

```bash
npx skills add evolutionlabs-core/beerus-skills -g
```

`-g` installs it for every project; leave it out to install it into the current one only. Add `-a claude-code opencode codex -y` to skip the questions.

### Claude Code

You can also install it as a Claude Code plugin:

```bash
/plugin marketplace add evolutionlabs-core/beerus-skills
/plugin install beerus@beerus-skills
```

### Update

```bash
npx skills update
```

## Try it

Start Beerus, then open your agent in the same folder.

```bash
beerus init
beerus up
```

Ask it in plain words:

```text
Create Bank A and Bank B, give Ada ₦50,000 at Bank A, and send ₦10,000 to Tunde at Bank B.
```

The agent loads the skill on its own. In OpenCode you can also type `@beerus` to load it.

## What you can do

| Ask your agent to | Example |
|---|---|
| Set up banks, customers and accounts | "Open a current account for Tunde at Bank B" |
| Send money and check balances | "Send ₦5,000 from Ada to Tunde and show both balances" |
| Quote charges without sending | "How much would it cost to send ₦10,000?" |
| Test failures | "Make Bank B time out and send a transfer to it" |
| Settle and reconcile | "Which bank owes the most? Settle now" |
| Build an app on Beerus | "Add payouts to my app using Bank A's business API" |

## Results

Measured with [Beerus Benchmark](https://github.com/evolutionlabs-core/beerus-benchmark) on Claude Haiku, using held-out tasks the skill was not written against.

| | Tasks passed |
|---|---|
| Without the skill | 16 of 20 |
| With the skill | 20 of 20 |

## What's inside

- [SKILL.md](skills/beerus/SKILL.md): the rules and common tasks
- [CLI commands](skills/beerus/references/cli.md): every command and flag
- [Business API](skills/beerus/references/business-api.md): for code that talks to a bank
- [Troubleshooting](skills/beerus/references/troubleshooting.md): fixes for common failures

## Contributing

When a Beerus release changes a command, update [cli.md](skills/beerus/references/cli.md) from `beerus <command> --help`, bump `version` in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, and run the benchmark with and without the skill before you open a pull request.

## License

AGPL-3.0. See [LICENSE](LICENSE).
