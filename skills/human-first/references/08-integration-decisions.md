# Comparison and integration decisions

## Source material
- `sources/original-ai-pattern-catalog.md`: 941 lines covering text (DE/EN), rhetoric, formats, UI, presentations, documents, charts, images, logos, video, audio, music and sources.
- `references/02-web-design-patterns.md`: specialised web checks with BLOCK / REWORK / WARN / KEEP plus K01–K08 and a render audit.

## How the material was merged
- Do not turn duplicated UI rules into two contradicting instances: `02` is the authoritative rule specification for websites; `03` adds concrete signal collections.
- For running text, marketing copy, emails, posts, CVs and website copy, read the writing reference `01` as an observation catalogue. `00` decides how binding a rule is.
- Block objectively false evidence or sources, placeholders and chat leftovers.
- Only review common stylistic devices or single words: they cannot reliably determine the origin of a text or design.
- For specific media, load the matching reference; do not carry rules over from other media (for example, "no Markdown in emails" does not mean "no Markdown in SKILL.md").

## Contradictions deliberately softened
- "Never use dashes" from the older catalogue is an optional editorial preference, not a format or origin error in itself.
- "Inter/Roboto/Space Grotesk are banned outright" would conflict with brand consistency and existing design systems; only replace uncritical defaults.
- "Motion only on state change" is too narrow; explanatory, functional animation is legitimate. Continuous animation still deserves particular scrutiny.
- "No lists and no Markdown" applies to unsuitable plain-text uses, not to documents, technical Markdown or functional structure.
- "One dominant element per page/slide" is a design aid, not a universal rule for data products or information pages.

## Maintenance
Give every new rule a medium, pattern, concrete action, exceptions, evidence level and update date. Do not automatically tighten a rule when sources conflict. When a replacement style becomes a pattern itself, update source and rule.
