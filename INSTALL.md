# Install

Human First is a skill in the open Agent Skills format. Every route below installs the same folder, `skills/human-first/`, or its short version, `AGENTS.md`.

## Claude Code

Inside Claude Code, as two separate prompts:

```
/plugin marketplace add Dimitrih0Ai/human-first
```
```
/plugin install human-first@human-first
```

Or from the shell:

```bash
claude plugin marketplace add Dimitrih0Ai/human-first
claude plugin install human-first@human-first
```

Restart Claude Code. Claude loads the skill on its own when a task fits; you can also call it as `/human-first:human-first`.

Without the plugin system:

```bash
git clone https://github.com/Dimitrih0Ai/human-first.git
cp -R human-first/skills/human-first ~/.claude/skills/human-first
```

## Codex

```bash
codex plugin marketplace add Dimitrih0Ai/human-first
codex plugin add human-first@human-first
```

Start a new thread afterwards. Call it with `$human-first`, or let Codex pick it from the description.

Without the plugin system, copy the folder into your skills folder:

```bash
git clone https://github.com/Dimitrih0Ai/human-first.git
cp -R human-first/skills/human-first ~/.agents/skills/human-first
```

## Skills CLI

The [skills CLI](https://skills.sh) copies the skill into the skills folder of many agents:

```bash
npx skills add Dimitrih0Ai/human-first
```

Pick the agent with `--agent`, and add `--global` to install for your user instead of the project.

## Other agents (rules file only)

Agents that read a rules file instead of skills (Cursor, Windsurf, Cline, GitHub Copilot, Aider, Zed, Jules, Amp and others): copy [`AGENTS.md`](AGENTS.md) into your project root, or into the rules location your agent uses (for example `.cursor/rules/`, `.windsurf/rules/`, `.github/copilot-instructions.md`). For Codex everywhere, add it to `~/.codex/AGENTS.md`.

`AGENTS.md` is the short version. It points to `skills/human-first/SKILL.md` for the full references.

## Uninstall

- Claude Code: `/plugin uninstall human-first@human-first`
- Codex: remove the plugin in Codex, or delete `~/.agents/skills/human-first`
- Copied folders or rules files: delete them.
