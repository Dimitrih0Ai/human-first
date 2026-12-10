# Human First

A skill for AI agents that keeps human-facing output from looking like generic AI output, without inventing facts to sound more convincing.

It covers English and German copy, website UI and design, slides, documents, charts, images, logos, video and audio. Each area has its own reference file, and the agent loads only the one it needs.

> Human First improves quality. It is not an AI detector, and it does not claim that a single font, colour or word proves AI origin. It looks at combinations and repetition.

## The skill

Human First is one skill in the open Agent Skills format: [`skills/human-first/SKILL.md`](skills/human-first/SKILL.md) plus its reference files. The short version, for agents that only read a rules file, is [`AGENTS.md`](AGENTS.md). Everything else in this repo only loads that skill into different agents.

## Install

**Claude Code**, as two separate prompts:

```
/plugin marketplace add Dimitrih0Ai/human-first
```
```
/plugin install human-first@human-first
```

**Codex:**

```bash
codex plugin marketplace add Dimitrih0Ai/human-first
codex plugin add human-first@human-first
```

**Many agents at once**, with the [skills CLI](https://skills.sh):

```bash
npx skills add Dimitrih0Ai/human-first
```

**Any other agent:** copy [`AGENTS.md`](AGENTS.md) into your project, or copy the `skills/human-first` folder into your agent's skills folder. Step by step: **[INSTALL.md](INSTALL.md)**.

## Before / after

A LinkedIn post for a small design studio, rewritten with Human First:

> **Before:** In today's fast-paced world, design is not just about aesthetics — it's about impact. 🚀 We're thrilled to announce our new workshop series! ✅ Seamless collaboration ✅ Cutting-edge methods ✅ Real results. Here's the kicker: it's free. Let that sink in. Thoughts?

> **After:** We're starting a new workshop series on design, and it's free to attend. Topic, dates and place: {{TODO}}. If you'd like to join, send us a message.

Nine patterns in one paragraph: a zeitgeist opener, a "not just X" contrast, a dash, emoji as structure, "thrilled to announce", buzzwords, "Here's the kicker", "Let that sink in" and "Thoughts?". The rewrite keeps every fact. "Real results" is gone because nothing backed it, and the missing details are marked `{{TODO}}` instead of being made up.

## What it does

- **Rules with weight.** Every rule is marked BLOCK, REWORK, WARN or KEEP, so "never invent a testimonial" is not treated like "Inter is a common font".
- **Clusters, not single tells.** Web design is checked against eight combination fingerprints (for example the standard SaaS landing page, the icon card factory, the scroll template). One signal is a hint; three or four from one cluster mean recompose.
- **No counter-uniform.** Swapping purple for beige or Inter for a display serif is not a fix. Alternatives have to come from the actual brand and content.
- **Truth first.** Invented numbers, logos, testimonials and fake status badges are always blocked, whatever the style.
- **Evidence levels.** Rules say whether they rest on a study, a vendor analysis, practitioner observation or nothing at all. Sources: [`references/07-evidence-sources.md`](skills/human-first/references/07-evidence-sources.md).

## Usage

The agent picks the skill up when a task produces human-facing content. You can also ask for it directly:

- "Audit this landing page with human-first and give me the rule IDs."
- "Rewrite this About page copy, use human-first."
- "Check this slide deck for generic AI patterns."

A web audit ends in a fixed format: BLOCK, REWORK, WARN, CLUSTER, IDENTITY, COPY, TRUST, VISUAL and a PASS or REWORK REQUIRED verdict.

## Structure

```
skills/human-first/
├── SKILL.md                          entry point and workflow
├── references/
│   ├── 00-core-rules.md              global priorities and rule strength
│   ├── 01-writing-patterns.md        copy, English and German
│   ├── 02-web-design-patterns.md     web design, authoritative rule set
│   ├── 03-web-additional-signals.md  extra web details (CSS values, patterns)
│   ├── 04-slides-documents-charts.md
│   ├── 05-images-logos.md
│   ├── 06-video-audio-music.md
│   ├── 07-evidence-sources.md        sources and how strong they are
│   └── 08-integration-decisions.md
└── sources/
    └── original-ai-pattern-catalog.md  full research catalogue
AGENTS.md                             short rules file for any agent
.claude-plugin/                       Claude Code plugin and marketplace
.codex-plugin/, .agents/plugins/      Codex plugin and marketplace
```

Everything is written in English. German example phrases and word lists stay in German, because they describe German text.

## Status

Version 0.1. A first integrated version, used in practice for a website audit and redesign. Not an empirically validated detector. Feedback and pull requests are welcome.

## License

MIT, see [LICENSE](LICENSE).
