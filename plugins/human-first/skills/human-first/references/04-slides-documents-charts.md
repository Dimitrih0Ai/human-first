# Presentations, documents and charts: source excerpt

> Not all of the patterns listed are scientifically proven AI fingerprints. Use them as quality questions: one precise message per slide, correct and traceable data, no unsupported evidence, editable charts, consistent semantics. Readability and format conventions take precedence over style rules.

## Presentations, documents and charts: same building blocks, same weaknesses

There is no frequency measurement for slides; almost all sources sell AI slide tools themselves (Moda, Plus AI, Alai, Gamma, Beautiful.ai) or design services, and have an interest in calling other tools' output "generic". Their lists still largely overlap. Gamma itself admitted in October 2026 that complaints about "sameness" and "AI smell" had been rising since early 2026, and rebuilt its editor because the old one only knew "a limited set of design components" ([SiliconANGLE](https://siliconangle.com/2026/10/06/exclusive-gamma-revamps-presentation-platform-to-make-output-look-more-human/)). Slides built from Claude or ChatGPT HTML are made of the same web components as AI websites and carry the same patterns. The strongest evidence in this area comes from a study on infographics: **99 out of 100** infographics generated with Nano Banana Pro contained at least one misleading element; invented data and internal contradictions stood out more than in human-made web charts ([Keck & Stöckl, AVI 2026](https://pure.fh-ooe.at/en/publications/when-ai-lies-with-charts-misleading-infographics-in-text-to-image/)). People still use AI widely: in a Canva survey, 51 % start every presentation with an AI draft, and 68 % think an AI deck could hurt the presentation ([TechIntelPro on Canva](https://techintelpro.com/news/ai/enterprise-ai/ai-can-design-slides-but-cant-fix-stage-fright-canva-study-finds)).

### Slide layout

| Pattern | Example | Why AI does it (short) | Instead | Evidence |
|---|---|---|---|---|
| Three equal columns with icons | Title plus three cards, each with icon, heading, two lines | "averaging effect": the most common grid | Layout by content type (comparison, sequence, single number) | Practice: [Moda](https://moda.app/blog/ai-slide-tools-generic-output), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Cards everywhere, nested, everything centred | "Cards Everywhere", "Nested Cards", "Center Everything", "Uniform Spacing" | small component set | Drop containers, left-align, use asymmetry | Practice: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Accent bars and small-caps labels | coloured bar on every block, uppercase label above the heading; alternating accent colours turn two colours into six | template chrome | White space, section marker in the master | Practice: [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Dashboard slide | row of oversized metric tiles, six numbers weighted equally | invites invented round numbers | One message per data slide, one native chart with real data | Practice: [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop) |
| Same density on every slide | same text widths, same card layout, no pacing; repetitive from slide 3 on | slides generated in isolation, no dramaturgy | Plan an arc: strong opening, dense middle, calm ending; break the pattern once on purpose (full-bleed image, one word) | Practice: [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made), [Gamma](https://gamma.app/explore/content/guides/what-ai-makes-presentations-that-dont-look-ai-generated) |
| Same layout for every content type | a comparison looks like a timeline; image always in the same spot | layout logic independent of content | Form follows message | Practice: [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made), [Gamma](https://gamma.app/explore/content/guides/what-ai-makes-presentations-that-dont-look-ai-generated) |
| Flat hierarchy, overcrowded | similar font sizes and weights, every area filled | completeness over clarity | One dominant element per slide | Practice: [Beautiful.ai](https://www.beautiful.ai/blog/ai-can-build-slides-fast--but-great-presentations-still-need-design-rules), [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made) |
| Emphasis in the wrong place | Copilot highlights a side point while the actual number stays small; falls back to the slide master | weak template (hard-coded colours, text boxes instead of placeholders) | Template with placeholders and sample slides | Practice: [SlideGenius](https://www.slidegenius.com/blog/copilot/copilot-powerpoint-limitations) |
| Numbering without order | 01, 02, 03 on points of equal rank | template | Numbers only for a real sequence | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list), [Capital & Compute](https://capitalandcompute.net/blog/fix-ai-slop-design/) |
| Dividers and decorative full-bleed images | identical lines between all sections; borderless images without information | decoration | White space; images only with a job to do | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Standard slide sequence | agenda, three pillars, metrics row, dotted timeline, three cards, CTA | component stock | Sequence derived from the argument | not evidenced as an AI marker (sequence as a whole) |

### Colour, type and effects on slides

| Pattern | Example | Why AI does it (short) | Instead | Evidence |
|---|---|---|---|---|
| AI palette | purple-blue gradient, washed-out blue, cyan on navy, neon on dark; SlidesGPT themes white or purple | average across templates | Brand colours: one background, one or two accents | Practice: [Moda](https://moda.app/blog/ai-slide-tools-generic-output), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [Anthropic skill](https://www.mintlify.com/anthropics/skills/reference/frontend-design) |
| Cream with muted red (2026) | warm cream background with muted red, across unrelated decks, clashing with the brand | new default after the purple ban | Brand palette or a deliberate three-colour palette | Practice: [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop) |
| Glass, glow, soft shadows | glassmorphism, glowing edges, default drop shadow on rounded rectangles | effect replaces decision | Flat and clear; if shadows, then one, consistent | Practice: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list); counter-position: [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made) recommends one subtle shadow |
| Uniform radius | all elements rounded to the same degree | default | Radius system | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Default fonts | Inter, Roboto, Arial, Open Sans, system font; Space Grotesk as the "alternative" | safe choice | A display face with character plus a calm text face, or the brand font | Practice: [Anthropic skill](https://www.mintlify.com/anthropics/skills/reference/frontend-design), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Serif italic flourish | sans-serif title with an italic serif phrase appended, on title, section and content slides | 2026 taste formula | One family, one size and weight per text level | Practice: [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop) |
| Bold serif everywhere | every heading in a heavy serif | trend as default | Deliberate choice | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Gradient and neon text | title or metric with gradient or glow | "impact" | Weight and size | Practice: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Headings that read like prompts | titles that sound like an instruction to a model | prompt leaks through | Statement titles | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Other fonts and colours | Poppins, Montserrat, teal | template ecosystems | as above | not evidenced as an AI marker |

### Icons and images on slides

| Pattern | Example | Why AI does it (short) | Instead | Evidence |
|---|---|---|---|---|
| Icon above every heading | large round icon above each column title | card template | Icons only where they explain something | Practice: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [Moda](https://moda.app/blog/ai-slide-tools-generic-output) |
| Emoji as icon | 🚀 in the slide title | no icon asset | SVG icon or none | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Mixed icon styles | filled illustration next to line icon, changing stroke widths | mixed sources | One set; icon weight matching the type | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list), [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made) |
| Stock and AI photos without purpose | generic images, AI photos with distorted anatomy | fill space | Own photos, screenshots, real work examples | Practice: [Gamma](https://gamma.app/explore/content/guides/what-ai-makes-presentations-that-dont-look-ai-generated), [Beautiful.ai](https://www.beautiful.ai/blog/ai-can-build-slides-fast--but-great-presentations-still-need-design-rules), [SiliconANGLE](https://siliconangle.com/2026/10/06/exclusive-gamma-revamps-presentation-platform-to-make-output-look-more-human/) |
| Floating decorative shapes, placeholder image | circles and blobs, grey image box | template leftover | Leave out | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| 3D blob illustrations on slides | glossy 3D shapes | image generator default | see the images chapter | not evidenced for slides |

### Diagrams, infographics and charts

| Pattern | Example | Why AI does it (short) | Instead | Evidence |
|---|---|---|---|---|
| Misleading infographic | invented data, inconsistent encoding, wrong chart type, incomplete axes, misleading framing | image model produces a plausible shape with no data behind it | Build the chart from real data with a charting tool, do not generate it as an image | Study: [Keck & Stöckl, AVI 2026](https://pure.fh-ooe.at/en/publications/when-ai-lies-with-charts-misleading-infographics-in-text-to-image/) (99 of 100) |
| Round numbers everywhere | 50 %, 3×, 10,000 | look invented | Exact values with source | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list), [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop) |
| Decorative mini charts | sparklines without data | decoration | Real data or nothing | Practice: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Default chart style | library colours and defaults | no customisation | Brand colours, direct labels | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Fake brand names | TechCorp, Acme Inc. in sample data | placeholder | Real or neutrally named data | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Badly designed charts in launch material | GPT-5 launch charts as "chart crimes" | no review | Check axes and proportions | Practice: [Carta](https://carta.com/data/linkedin-gpt5-chart-crimes-still-exists/) |
| Typographic uncanny valley | the same percent sign rendered differently, wobbling baselines, tracking and stroke widths | text generated as an image | Set text as real text | Practice: [Venngage](https://venngage.com/blog/ai-slop-in-design/) |
| Overcrowding and recurring furniture | photos, icons, badges, checklists, testimonials, several CTAs; brush-stroke banners, circle icons, info boxes, dividers | "richness as finish" | White space, one focus | Practice: [Venngage](https://venngage.com/blog/ai-slop-in-design/), [Mika Reyes](https://mikareyes.com/ai/how-to-spot-ai-made-graphic-design-and-posters.md) |
| Style clash within an image | flat vector blocks next to a photorealistic 3D object next to rough type; several typefaces without logic | styles averaged | One rendering style | Practice: [Mika Reyes](https://mikareyes.com/ai/how-to-spot-ai-made-graphic-design-and-posters.md) |
| Tiny repeated text | a table row in microscopic type repeated five times | pattern filling | Check the content | Practice: [Mika Reyes](https://mikareyes.com/ai/how-to-spot-ai-made-graphic-design-and-posters.md) |
| Uniform grain and micro-detail (GPT Image 2) | the same grain on paper, glass, skin, metal; overloaded detail on labels and connectors | detail as a substitute for quality | Calm surfaces, material-appropriate texture | Practice: [DEV](https://dev.to/jacob_is_surfing/why-gpt-image-2-infographics-often-look-ai-generated-2eeh) |
| LinkedIn slides from Canva AI or NotebookLM | tidy at first glance, errors and nonsense on a closer look | generated without review | Check every statement against its source | Practice: [t3n](https://t3n.de/news/ki-bilder-social-media-anleitung-slop-vermeiden-1760151/) |
| Garbled text in infographics | letter salad | 2023/2024 image models | outdated as a marker; still set text instead of generating it | Practice (outdated): [imgkey](https://imgkey-com.pages.dev/ai-image-tells/) |
| Generic diagram shapes | hub and spokes, funnel, cycle arrows over every text; arrows without meaning; donut for everything; beige ChatGPT infographic | shape stock of text-to-diagram tools | Shape follows the logic of the message | not evidenced |

### Documents and PDFs

| Pattern | Example | Why AI does it (short) | Instead | Evidence |
|---|---|---|---|---|
| Emphasis epidemic | bold in almost every paragraph, every bullet with a bold label, headings every two or three paragraphs | raters rewarded formatting; Markdown training | Emphasis rare and targeted | Practice: [aismells](https://aismells.pages.dev/emphasis-epidemic.html) |
| Info box with side stripe | callout with a thick coloured left border | "Lazy Border Accents" | Put the key message in the text | Practice: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Emoji headings | "📊 Results", "🎯 Goals" | chat style | Heading without emoji | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Divider between everything | a line after every section | decoration | Spacing | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Throat-clearing intros | section intro repeats the heading | redundancy | Start with the content | Practice: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Key insight boxes and table flood | "💡 Key Insight" boxes, tables for three values | chat formatting | Running text | not evidenced |
| HTML export look | PDF from chat HTML with cards, gradient title, emoji headings | web components in a document | Document template instead of a web page | not evidenced (derived from the slide patterns) |
