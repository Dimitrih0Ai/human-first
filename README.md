# Human First

A skill for AI coding agents that keeps human-facing output from looking like generic AI output, without inventing facts to sound more convincing.

It covers German and English copy, website UI and design, slides, documents, charts, images, logos, video and audio. Each area has its own reference file, and the agent loads only the one it needs.

> Human First improves quality. It is not an AI detector, and it does not claim that a single font, colour or word proves AI origin. It looks at combinations and repetition.

## What it does

- **Rules with weight.** Every rule is marked BLOCK, REWORK, WARN or KEEP, so "never invent a testimonial" is not treated like "Inter is a common font".
- **Clusters, not single tells.** Web design is checked against eight combination fingerprints (for example the standard SaaS landing page, the icon card factory, the scroll template). One signal is a hint; three or four from one cluster mean recompose.
- **No counter-uniform.** Swapping purple for beige or Inter for a display serif is not a fix. Alternatives have to come from the actual brand and content.
- **Truth first.** Invented numbers, logos, testimonials and fake status badges are always blocked, whatever the style.
- **Evidence levels.** Rules say whether they rest on a counted sample, repeated practitioner observation or design judgement. Sources are listed in `plugins/human-first/skills/human-first/references/07-evidence-sources.md`.

## Install

### Claude Code (plugin)

Inside Claude Code:

```
/plugin marketplace add Dimitrih0Ai/human-first
/plugin install human-first@human-first
```

Or from the shell:

```bash
claude plugin marketplace add Dimitrih0Ai/human-first
claude plugin install human-first@human-first
```

Restart Claude Code afterwards. The skill is then available as `/human-first:human-first`, and Claude also loads it on its own when a task fits.

Or copy the skill folder by hand:

```bash
git clone https://github.com/Dimitrih0Ai/human-first.git
cp -R human-first/plugins/human-first/skills/human-first ~/.claude/skills/human-first
```

### Codex

```bash
git clone https://github.com/Dimitrih0Ai/human-first.git
cp -R human-first/plugins/human-first/skills/human-first ~/.agents/skills/human-first
```

Optionally add the lines from `AGENTS.global.example.md` to `~/.codex/AGENTS.md`. Call it with `$human-first` or let Codex pick it from the description.

### Other agents

The skill is plain Markdown: `SKILL.md` is the entry point and links to the reference files. Any agent that supports skill folders can use it.

## Usage

The agent picks the skill up when a task produces human-facing content. You can also ask for it directly:

- "Audit this landing page with human-first and give me the rule IDs."
- "Rewrite this About page copy, use human-first."
- "Check this slide deck for generic AI patterns."

A web audit ends in a fixed format: BLOCK, REWORK, WARN, CLUSTER, IDENTITY, COPY, TRUST, VISUAL and a PASS or REWORK REQUIRED verdict.

## Structure

```
.claude-plugin/marketplace.json      marketplace entry
plugins/human-first/
├── .claude-plugin/plugin.json       plugin manifest
└── skills/human-first/
    ├── SKILL.md                         entry point and workflow
    ├── references/
    │   ├── 00-core-rules.md             global priorities and rule strength
    │   ├── 01-writing-patterns.md       copy, DE and EN
    │   ├── 02-web-design-patterns.md    web design, authoritative rule set
    │   ├── 03-web-additional-signals.md extra web details (CSS values, patterns)
    │   ├── 04-slides-documents-charts.md
    │   ├── 05-images-logos.md
    │   ├── 06-video-audio-music.md
    │   ├── 07-evidence-sources.md       sources and how strong they are
    │   └── 08-integration-decisions.md
    └── sources/
        └── original-ai-pattern-catalog.md full original research catalogue
```

Everything is written in English. German example phrases and word lists stay in German, because they describe German text.

## Status

Version 0.1. A first integrated version, used in practice for a website audit and redesign. Not an empirically validated detector. Feedback and pull requests are welcome.

## License

MIT, see [LICENSE](LICENSE).
