# Anti-AI patterns: concrete no-gos for AI-generated web design

> **File type:** reference module for `human-first`  
> **Version:** 0.1 · **As of:** 14 Nov 2026 · **Copy checks:** German and English  
> **Areas:** typography, icon motifs, copy, hero, information architecture, components, colour, imagery, motion, responsive, trust signals and overall visual impression.

## 0. Brief: do not produce the next generic look

**Goal:** Websites should neither reproduce the conspicuous default patterns of AI website builders nor, uncritically, their now equally typical "anti-AI" counter-aesthetic. Decisions must visibly come from **product, brand, audience, real content and context of use**.

**Always separate two questions:**

1. **Is this element a recurring AI default?** → check against the catalogue.
2. **Does it have a real, verifiable function or brand reason here?** → keep it if so.

A single `Inter`, `Lucide`, a card, a purple button or a centred hero headline is **no proof** of AI design. **Combinations, frequency, uniformity and decisions detached from content** are the stronger signals. Do **not** automatically replace a variant identified as generic with the opposite trend (e.g. purple → beige; Inter → Fraunces; cards → bento). Derive the alternative anew from the specific project.

### Priorities (highest first)

1. Explicit requirements, existing branding and existing design systems.
2. Truthful content, functional UX, accessibility and readability.
3. Product-specific, consistent design.
4. Avoiding the AI patterns listed below.
5. Personal taste and fashion trends.

**Scope:** new website or redesign. On existing sites, do not swap out established, justified decisions at random. Document in `design-direction.md` when a conspicuous decision is kept on purpose. The main skill's hybrid mode is **autonomous by default**; three design directions are offered **only on request**.

### Rule strength

- **BLOCK**: do not produce or publish. Either factually misleading, empty, or an unjustified, especially conspicuous default cluster. Justified exceptions only where explicitly named.
- **REWORK**: do not adopt as an AI default; if already present, rework it or give a concrete project-specific justification.
- **WARN**: conspicuous single feature; only relevant together with other signals. Not a ban on its own.
- **KEEP**: allowed and possibly necessary for UX. Do not work against convention just to be different.

### Evidence quality

- **A: counted in a published sample:** measurement by [plagio.dev](https://plagio.dev/blog/ai-design-tells-measured) with 122 AI-builder and 125 comparison websites (November 2026). **Exploratory convenience sample**, not a representative or peer-reviewed causal study. Percentages are descriptive only.
- **B: recurring documented designer/community observation:** e.g. [The New Yorker, June 2026](https://www.newyorker.com/culture/infinite-scroll/the-ai-design-aesthetic-thats-taking-over-the-internet), [Anthropic, Frontend Design](https://claude.com/resources/articles/improving-frontend-design-through-skills), [slop-detect](https://www.slop-detect.com/docs). Valuable heuristic, **not** proof of origin.
- **C: design heuristic / subjective warning sign:** assess only together with other features.

---

## 1. Global hard no-gos (always check)

| ID | Don't | Do instead | Status |
|---|---|---|---|
| G01 | Invent testimonials, people, avatar photos, star ratings or quotes | Only verified testimonials with consent/source; otherwise leave the section out | **BLOCK** |
| G02 | Invent customer counts, "10k+ users", "99.9% uptime", revenue, time savings, awards or certificates | A verified number with context, period and origin; otherwise no number | **BLOCK** |
| G03 | Use customer or partner logos without an actual relationship | Only real, permitted logos; otherwise concrete references or use cases without logos | **BLOCK** |
| G04 | Use "Live", "Online", "New", "Beta", "Popular", "Trending", "Trusted" as decorative badges without a real state | Badge only for a real status with a meaningful message | **BLOCK** |
| G05 | Pass off product screenshots, fake dashboards, terminal output or performance curves as real functionality | Real UI/data or **clearly labelled** concept graphics | **BLOCK** |
| G06 | Write an H1 that fits accounting, fitness and marketing equally well | Name the audience, the concrete problem and/or the genuinely unique mechanism | **BLOCK** |
| G07 | Generate "Hero → 3 feature cards → numbers → testimonials → FAQ → final CTA" by default without checking the content | Derive the section order from user questions, product evidence and tasks | **REWORK** |
| G08 | Fill every subpage with the same card/eyebrow/headline grammar regardless of its purpose | A suitable content structure per page type; keep type and navigation systematically consistent | **REWORK** |
| G09 | Add UI elements only to look "professional", "modern", "AI-powered" or "premium" | Every conspicuous element needs an information, navigation or brand function | **REWORK** |
| G10 | Make the anti-AI counter-uniform "beige + rust + display serif + italic word + mono eyebrow" the new standard | Determine style from the real brand and content, independent of that | **REWORK** |

---

## 2. Fonts and typography

**Concrete observation:** in the 247-site sample, `Inter/system font` was found on **51 % of AI vs. 30 % of comparison sites**; the group `Space Grotesk / Geist / Instrument Serif / Syne / Fraunces` on **8 % vs. 2 %**. That is a warning sign for uncritical defaults, **not a font blacklist**. [Source](https://plagio.dev/blog/ai-design-tells-measured)

### 2.1 Watchlist of concrete font families (WARN, do not replace automatically)

- **Generic UI defaults:** `Inter`, `Roboto`, `Arial`, `system-ui`, `SF Pro` (where applicable), `Helvetica`.
- **Current toolchain / "designerly" defaults:** `Geist`, `Space Grotesk`, `Instrument Serif`, `Syne`, `Fraunces`, `Outfit`, `Sora`.
- **Recurring editorial substitute fonts:** `Playfair Display`, `Lora`.
- **Decorative tech default:** `JetBrains Mono`.

**Rule:** if one of these families is chosen for a **new** brand project, the design must silently answer internally: "Why this font for exactly this product?" No font change because of the name alone. Consider availability, glyph coverage, loading performance, readability, correct licence and suitable weights.

| ID | Recognisable pattern | Don't | Instead / check question | Status / evidence |
|---|---|---|---|---|
| T01 | Whole site in Inter/Geist/system with no type concept | Adopt the default blindly from the scaffold | Define roles for display, reading, UI and numeric type per project | WARN · B |
| T02 | `Space Grotesk` automatically as "not Inter" | Use the counter-default | First consider other concrete type directions; justified Inter use is allowed too | REWORK · B |
| T03 | `Instrument Serif` + neutral sans as instant luxury | Use a serif pairing without brand context | Serif only if an editorial character genuinely carries the content | WARN · B |
| T04 | Fraunces/Syne/Outfit/Sora automatically as "unique" | Swap in the next popular generator font | Judge suitability by character and real content samples | WARN · B/C |
| T05 | Monospaced label above almost every heading | Simulate a tech aesthetic with unnecessary mono eyebrows | Show a category only if it carries additional information | REWORK · A/B |
| T06 | Small UPPERCASE with heavy tracking above every section | Start every H2 with a redundant mini line | Delete superfluous labels; build section hierarchy through content and type | REWORK · A |
| T07 | A single italic serif word in a large sans H1 | Decorative accent word as a universal taste formula | Derive emphasis from the statement and brand voice, not as an AI signature | WARN · B |
| T08 | A whole abstract phrase at 72–96 px with `letter-spacing:-.06em` | Create display impact through huge type and tight tracking alone | Shorten/sharpen the H1 content; tie size to line length, font and viewport | WARN · B |
| T09 | Three expressive font families without distinct roles | Style stack instead of system | Give each font a clear role, weights and priorities | REWORK · C |
| T10 | `JetBrains Mono` for every number and tag because "AI / dev" | Monospace as arbitrary decoration | Mono for code, tabular numbers or a justified brand identity | WARN · B |
| T11 | Same heading size and line length everywhere | Set sections like generated slides | Derive type hierarchy from content and text density | REWORK · C |
| T12 | Only scale desktop typography down linearly for mobile | Force the same line lengths and breaks | Recompose mobile H1, line lengths and image order | REWORK · C |

**Measurement note A:** small uppercase labels above section titles appeared on **25 % AI / 5 % comparison** sites in the sample. [Source](https://plagio.dev/blog/ai-design-tells-measured)

---

## 3. Icon motifs and icon treatment

**Do not ban the icon library:** Lucide, Heroicons, Phosphor, Tabler and Radix are normal, usable libraries. Lucide was more common on AI-builder sites in the sample, but the author **deliberately left library fingerprints out of the visual score**. [Source](https://plagio.dev/blog/ai-design-tells-measured)

### 3.1 Concrete icon motif warning list (names differ by library)

`Sparkles`, `Sparkle`, `Stars`, `Wand`, `WandSparkles`, `MagicWand`, `Bot`, `Brain`, `BrainCircuit`, `Rocket`, `Zap`, `Bolt`, `Globe`, `Shield`, `ShieldCheck`, `Gauge`, `Workflow`, `CircleCheck`, `MessageCircle`, `ArrowUpRight`, `TrendingUp`.

**These motifs are not banned outright.** What matters is their use as a **substitute for meaning**: Sparkles automatically standing for "AI", Rocket for "launch", Shield for "secure", Globe for "global", Zap for "fast", without a real statement.

| ID | Don't | Do instead | Status / evidence |
|---|---|---|---|
| I01 | Automatically put ✨/`Sparkles` next to every AI feature | If an icon is needed, depict the specific operation; otherwise leave it out | REWORK · B |
| I02 | Use `Brain`, `Bot`, `Rocket`, `Zap`, `ShieldCheck` for generic feature copy | Visualise a concrete object or action; do not simulate a claim through metaphor | REWORK · B |
| I03 | Put every feature icon in an identical 40–48 px coloured rounded-square tile | Icon directly at the label, in a functional context, or no icon | REWORK · A/B |
| I04 | Give every icon tile a different pastel colour | Differentiate colours only for real category/status meaning | WARN · B |
| I05 | Decorate every card/icon row with `ArrowUpRight` | Arrow only for genuinely navigable or directional interaction | WARN · B |
| I06 | Six nearly identical icons with equal visual weight | Prioritise content and show it as a real product view, list or comparison if appropriate | REWORK · A/B |
| I07 | Emoji ⚡🚀✨🤖 as the standard UI symbols of a professional brand | Consistent icon language or real content; emoji only for a deliberately casual brand voice | WARN · B |
| I08 | Mix of outline, filled, duotone and emoji symbols without a system | One consistent icon grammar with semantically justified exceptions | REWORK · C |

**Measurement note A:** icon in a tinted square above every feature heading: **11 % AI / 1 % comparison** in the 247-site sample. [Source](https://plagio.dev/blog/ai-design-tells-measured)

**Decision test:** if removing the icon makes neither understanding nor navigation worse, remove it. It can make sense for real tool/file types, controls, status or accessibility.

---

## 4. Copy, H1, section headings, CTAs and microcopy

### 4.1 English warning list: verbatim formulas

`Unlock your potential` · `Unlock the power of …` · `Elevate your …` · `Supercharge your workflow` · `Transform the way you …` · `Reimagine …` · `Revolutionize your …` · `The future of X is here` · `Your all-in-one platform for …` · `Everything you need to …` · `Built for teams that …` · `Designed to help you …` · `Work smarter, not harder` · `Seamless from start to finish` · `Effortless …` · `Powerful. Simple. Fast.` · `Not just X. A better way to Y.` · `More than X — it’s Y.` · `X, reimagined.` · `Built different.` · `Where X meets Y.` · `Say goodbye to X.` · `Ready to transform your X?` · `Start your journey today.`

### 4.2 German warning list: equivalent formulas

`Entfalte dein volles Potenzial` · `Nutze die Kraft von …` · `Bringe X auf das nächste Level` · `Revolutioniere dein Business` · `Transformiere die Art, wie du …` · `Die Zukunft von X beginnt jetzt` · `Alles, was du für X brauchst` · `Die All-in-One-Lösung für …` · `Einfach. Schnell. Sicher.` · `Mühelos zu …` · `Nahtlos integriert` · `Mehr als nur X` · `Nicht einfach X, sondern Y` · `X neu gedacht` · `Bereit für den nächsten Schritt?` · `Starte noch heute` · `Jetzt durchstarten` · `Alles aus einer Hand` · `Ganzheitliche Lösungen` · `Intelligent. Effizient. Innovativ.`

### 4.3 Generic CTAs (context-dependent warning signs)

`Get Started`, `Learn More`, `Try for Free`, `See It in Action`, `Explore`, `Discover More`, `Mehr erfahren`, `Jetzt starten`, `Kostenlos starten`, `Entdecken`, `Loslegen`.

**Important:** these words also appear on hand-designed sites. The sample found catch-all buzzwords such as `unlock`, `seamless`, `supercharge` on **9 % AI and 9 % comparison** sites. A **single-word blacklist is not defensible**. Raise the alarm for interchangeable formulas **plus** a lack of product specifics. [Source](https://plagio.dev/blog/ai-design-tells-measured)

| ID | Don't | Do instead | Status / evidence |
|---|---|---|---|
| C01 | "X, reimagined." as H1 without explanation | Say what is different, for whom and how | REWORK · B |
| C02 | "Not X. Y." / "Not X, but Y" by reflex | Give a precise fact or benefit instead of an artificial antithesis | WARN · B |
| C03 | "Fast. Secure. Effortless." as standard | Prioritise verifiable product features or user tasks | WARN · B |
| C04 | "Unlock / Elevate / Transform" without a direct object or mechanism | Name the concrete action, result and limitation | REWORK · B |
| C05 | H1 and subline repeat the same claim in other words | The subline adds something: how it works, audience, evidence or limitation | REWORK · C |
| C06 | Give every section an H2 like "The future of …" or "Why choose us" | Use the reader's question, a real feature or a use case as the heading | REWORK · B |
| C07 | Label **all** CTAs "Get Started" or "Learn More" | Name the click target: "Watch the demo", "Check pricing", "Open a sample quote" | WARN · C |
| C08 | Invented customer vocabulary, unsupported promises of success | Take product properties from the brief, code, docs or verified data | BLOCK |
| C09 | Ten buzzwords in short hero/feature copy | Cut unnecessary intensifiers, make verbs and nouns concrete | REWORK · B |
| C10 | Symmetrical three-word claims everywhere | Only use real groups of three; allow different text lengths | WARN · B |
| C11 | Customer quotes as a generic stock person with an initial, "Sarah M." | Verified person or no testimonials | BLOCK |
| C12 | An artificial "friendly AI" tone with the same sentence melody on every page | Tone based on existing brand copy, audience and technical language | REWORK · C |
| C13 | Excessive dashes and staged contrasts as an advertising style | Natural sentence structure and project-specific language | WARN · B/C |
| C14 | "Frequently Asked Questions" at the end by default, even though no real questions exist | FAQ only for known objections, support questions or search intent | REWORK · C |

### Copy portability test (hard)

> Could the H1 together with its subline be moved almost unchanged to accounting software, a fitness product and an agency site?

**If yes:** rewrite it **before** the layout is decided. Do not invent product features to sound more concrete. With an insufficient brief, write factually rather than claim something.

---

## 5. Hero, page architecture and navigation

| ID | Recognition signal / don't | Do instead | Status / evidence |
|---|---|---|---|
| H01 | Hero: thin "New/Beta" pill → centred XXL H1 → vague subline → two CTAs → mockup | Compose the hero from the main task, the line of evidence and a real product view | REWORK · A/B |
| H02 | "Announcing …" / "Available now" as a pretty but empty hero pill | Only a real announcement with a relevant date/link/status | BLOCK if untrue; otherwise WARN |
| H03 | Make one gradient highlight word in the H1 the standard signature | Emphasis through content, semantic weight or project-specific typography | WARN · B |
| H04 | Two equally loud CTAs in every hero by default | A clear primary task; a secondary action only for a distinct user intent | WARN · B |
| H05 | Put an invented browser/dashboard mockup under every hero | Show a real product function, work result, object or process | BLOCK if presented as real; otherwise REWORK |
| H06 | The same hero on every newly generated website | Brand, audience and product mechanics must visibly change the composition | REWORK · B |
| H07 | Always a header with logo left, 4 nav links centred, pill CTA right as an unchangeable default | Develop navigation from site scope and user paths; keep familiar patterns deliberately | WARN · C |
| H08 | The same section order for every product (features → social proof → pricing → FAQ) | Decide by information need, buying process, conversion and trust questions | REWORK · B |
| H09 | All sections in exactly the same two-column structure with alternating left/right graphics | Sequence from the actual content hierarchy; do not repeat rhythm mechanically | REWORK · B |
| H10 | Fill the footer with five columns of fantasy links or empty claims | Only existing targets, legally required links and useful navigation | REWORK · C |

**Measurement note A:** hero pill **17 % AI / 4 % comparison**. [Source](https://plagio.dev/blog/ai-design-tells-measured)

---

## 6. Components, feature grids, bento, cards, tables and social proof

| ID | Don't | Do instead | Status / evidence |
|---|---|---|---|
| U01 | Produce exactly **3 or 6 identical feature cards** by default | Number based on real features; information architecture and presentation suited to the content | REWORK · A |
| U02 | Every card gets icon tile → H3 → two lines of copy → arrow | Remove repeated decoration; show real product/content differences | REWORK · A/B |
| U03 | **Bento wall** as a substitute for missing information hierarchy | Unequal areas only if meaning and content density are unequal too | REWORK · B |
| U04 | Cards inside cards inside cards | Build hierarchy with type, space, groups and dividers where possible | REWORK · B |
| U05 | Every card gets the same shadow, radius, hover lift and minimum height | Define component roles; heights may vary with content | WARN · B |
| U06 | Every card gets a random pastel colour | Category colours only with real semantics; otherwise calm system colours | WARN · B |
| U07 | Steps **01/02/03** for three **non-sequential** benefits | Numbers only for a process, order or priority; otherwise real categories | REWORK · A/B |
| U08 | Default stat bar "10k+ / 99.9% / 24/7" without evidence | Verified metrics with period and source; otherwise leave out | BLOCK |
| U09 | Fake logo wall or endless logo marquee | Real customer/partner logos with permission; real cases beat fake proof | BLOCK if invented |
| U10 | "As Seen In" without a real press source | Only verifiable mentions with links | BLOCK |
| U11 | Testimonial cards with five stars, avatar initials and invented roles | Verified voices or factual product evidence | BLOCK |
| U12 | All FAQ questions/answers from a standard SaaS template | Only real buying, support or feature questions | REWORK · C |
| U13 | Pricing with an artificial "Most Popular"/glow when no real favourite is justified | Transparent prices, differences and terms; a recommendation only with a reason | BLOCK if misleading |
| U14 | Build dashboards from decorative KPIs and placeholder charts | Real tasks and states, traceable data, meaningful empty states | BLOCK if fake is presented as productive |
| U15 | Every area as the same visually isolated box | Structure also through spatial proximity, lines, type and clear grouping | REWORK · B |
| U16 | Use tabs, accordions or sidebars only because the library offers them | Interaction patterns based on quantity, user question and task | WARN · C |
| U17 | Add ribbons, status pills and labels to every feature row | Status only for a real state; otherwise delete | REWORK · B |

**Measurement note A:** 3/6 identical cards **30 % AI / 11 % comparison**; numbered steps **20 % / 7 %**; default Tailwind shadows **27 % / 5 %**. [Source](https://plagio.dev/blog/ai-design-tells-measured)

---

## 7. Colours, gradients, glows, shapes and material

**Do not ban:** purple, beige, orange, dark mode, border radius, gradients, shadows or glassmorphism as such. **Ban:** their unreflected combination into recognisable packages.

| ID | Recognisable pattern / don't | Do instead | Status / evidence |
|---|---|---|---|
| V01 | **Purple/indigo gradient + gradient headline + glow blob + glass cards** as the universal AI/tech look | Project-specific colour and material logic; a different composition, not a colour swap | REWORK · B |
| V02 | Take violet/indigo `#6366f1`, `#8b5cf6` blindly from Tailwind | Use existing brand tokens or a deliberately developed palette | WARN · B |
| V03 | **Cream/beige + rust/terracotta + serif + italic H1 + mono eyebrows** as the automatic "human" answer | Do not go via style cliché; derive identity from brand/medium/content | REWORK · B |
| V04 | Glowing aurora/mesh gradient blobs over large areas replacing content | Visual elements only with concrete identity, information function or real art direction | REWORK · B |
| V05 | Glassmorphism on almost all panels | Glass only with a comprehensible layer relationship and readable contrast | REWORK · B |
| V06 | Coloured edge glow or border stripe on every card | Meaning/semantics instead of arbitrary colour accents | WARN · B |
| V07 | `rounded-2xl`/`rounded-3xl` on every container and `rounded-full` on every button | Derive radius from component roles and brand character | WARN · B |
| V08 | Shadows everywhere instead of real information hierarchy | Flat surfaces/dividers/spacing where there is no elevation | WARN · B |
| V09 | Every card/section in a different pastel tone although the categories are equal | Justify colours by status, meaning or the chosen brand | REWORK · B |
| V10 | Dark site + weak grey for almost all body text | Actually check contrast, reading task and visual weight | REWORK · C |
| V11 | CSS colour values from a standard kit without a brand or usage reason | Document tokens deliberately (`background`, `surface`, `text`, `accent`, `state`) | WARN · C |
| V12 | Maximum effect stack: noise + glows + blur + glass + shadows + gradient in one hero | One deliberately prioritised visual mechanism instead of piling up effects | REWORK · C |

**Important counter-finding:** large violet/indigo areas were found on **2 % AI / 6 % comparison** sites in the sample; buzzwords and purple buttons were not meaningful single markers. [Source](https://plagio.dev/blog/ai-design-tells-measured)

---

## 8. Imagery, illustrations, mockups and "fake tech"

| ID | Don't | Do instead | Status / evidence |
|---|---|---|---|
| B01 | Abstract 3D glass sphere/blob as an interchangeable hero image | Real product, material, process, people, place or own illustration | REWORK · B/C |
| B02 | Present a generic AI team photo as the real team | Only show real people or label AI visuals explicitly | BLOCK if deceptive |
| B03 | Surreal AI hands, robot heads or a "glowing brain" as the standard visual | Show product context, function and the actual user environment | REWORK · B/C |
| B04 | Fictional macOS window bars/terminals purely as tech decoration | Real product view/code sample with a real function, or drop the window mock-up | REWORK · B |
| B05 | Stock-like image mix without a recurring perspective/light/colour world | Consistent picture editing tuned to brand and content | WARN · C |
| B06 | Charts/mockups with meaningless numbers, table rows and dummy text as "filler" | Real data or clearly labelled demo data with understandable axes/labels | REWORK; BLOCK if presented as truth |
| B07 | Every illustration from the same unmotivated Lottie/3D library | If illustration, then specifically defined shapes, material, perspective and content | WARN · C |
| B08 | Rely entirely on decorative images although real photos/screenshots exist | Prioritise available original images and the real product workflow | REWORK · A/B |

**Measurement note A:** photos/video on at least about 15 % of the page area: **38 % AI / 60 % comparison**; large custom illustrations: **5 % / 12 %**. This is **not** a requirement to put photos on every page. [Source](https://plagio.dev/blog/ai-design-tells-measured)

---

## 9. Animation, hover and micro-interactions

| ID | Don't | Do instead | Status / evidence |
|---|---|---|---|
| M01 | The same fade-up/scroll reveal on almost **all** sections | Animation only for functional orientation or a few deliberately designed moments | REWORK · B |
| M02 | Every card lifts with `translateY(-4px)` and a stronger shadow | Hover communicates real clickability/state change; not purely mechanical | REWORK · B |
| M03 | Stagger effects everywhere with identical delays | Use animation according to information priority and user flow | WARN · B |
| M04 | Cursor-following spotlight as a universal hero feature | Only for a deliberately interactive concept with good performance/accessibility behaviour | WARN · B |
| M05 | Pulsing green "Live" dot without a real live state | A static, true status or no dot at all | BLOCK |
| M06 | Endless ticker/marquee for static marketing terms | Static presentation; motion only for ticker-like real information or a justified brand | REWORK · B |
| M07 | Every button with glow/ripple/bounce and icon movement | One coherent, controlled interaction system | WARN · C |
| M08 | Ignore `prefers-reduced-motion` | Respect motion reduction; keep function without motion | BLOCK (accessibility) |

---

## 10. Mobile, responsive and functional UX

These rules are **quality requirements**, not claims that they prove AI origin.

| ID | Don't | Do instead | Status |
|---|---|---|---|
| R01 | Only stack desktop `grid-cols-3` → `grid-cols-1` | Check information hierarchy, image cropping, order and interactions on mobile | REWORK |
| R02 | Leave all hero decoration (pills, glows, browser frames, redundant CTAs) unchanged at 320–360 px | Prioritise content on small screens; reduce decorative load | REWORK |
| R03 | Shrink a desktop screenshot so much that text becomes unreadable | A crop, real mobile UI or a step-by-step view | REWORK |
| R04 | Horizontal scrolling caused by large display headlines or wide cards | Reflow without loss of information, except for justified data components | BLOCK (accessibility) |
| R05 | Hover-only controls or missing keyboard focus | Consider keyboard, touch and visible focus | BLOCK (accessibility) |
| R06 | Ban conventional, well-known UX patterns to look "more human" | Keep navigation, forms, checkout, tabs, sidebars and tables where genuinely needed | KEEP |
| R07 | Only estimate mobile in a browser simulator without checking the layout | Visually check at least 320/360, 768, 1280 and wide desktop | REWORK |

Reference: [WCAG 2.2](https://www.w3.org/TR/WCAG22/) (including reflow, contrast, focus, target size). **Accessibility must never be sacrificed to an anti-AI rule.**

---

## 11. The most conspicuous combination fingerprints

Check **clusters**, not just single tokens. On a new website, the following bundles are **REWORK** without a concrete project reason:

| Cluster | Features that occur together | How to recognise it | Countermeasure |
|---|---|---|---|
| **K01 · Standard vibe-code SaaS** | White/near-black + purple gradient + centred hero + pill + 2 CTAs + mockup + 3 cards + icons + FAQ | Model default from countless landing pages | Develop page order, hero evidence and components anew from real user questions |
| **K02 · 2026 editorial "human" preset** | Cream + terracotta/rust + large display serif + one italic word + mono eyebrows + hairlines + ticker | The AI counter-cliché marketed as anti-AI | Derive colour/type/grammar from the real brand character rather than the trend |
| **K03 · Icon card factory** | 3/6 cards + 40–48 px tinted icon square + H3 + two lines of copy + identical hover animation | Modules feel interchangeable | Re-prioritise features and choose a suitable content form |
| **K04 · Fabricated trust** | 10k+ users + 99.9% uptime + fictional customer logos + anonymous five-star quotes | Fake proof without sources | Delete unsupported claims entirely; use real evidence |
| **K05 · AI magic** | Sparkles + brain/bot/rocket + "supercharge" + gradient headline + glowing shapes | AI is explained graphically as magic instead of function | Show the actual AI steps, results and limits |
| **K06 · Dashboard sludge** | Identical KPI cards + empty fake charts + colourful status chips + semi-transparent panels | The mock-up feels like a UI kit | Real primary actions, state machine and product-related data hierarchy |
| **K07 · Scroll template** | The same eyebrows + split sections + fade-up + hover lift + final CTA, repeated endlessly | Content was subordinated to a motion/component scheme | Break sections by content; remove repeated decorative code |
| **K08 · Fake technical** | Pseudo-terminal + browser chrome + monospace everywhere + copy about "innovation" | "Tech" is merely asserted | Real workflows/API examples or documented product views |

### Combination gate (the skill's own heuristic, **not** a measured research rule)

1. **Single feature:** flag as a hint; no problem if it is a legitimate design decision.
2. **≥ 3 signals from one cluster within one hero/section area:** raise a strong warning, check the project justification.
3. **≥ 4 signals from one cluster** or **the same template ≥ 3 times on one page:** do **not** accept the section; recompose it, unless a deliberate, functional reason is documented.
4. **Misleading content, false status, invented evidence:** always BLOCK, regardless of style.
5. **Never** jump into the other cluster as an automatic fix (K01 → K02 is not a success).

If a rule violation is **justified and necessary**, document it briefly: `rule ID → reason → why there is no better alternative`. Existing brand guidelines and functional components take precedence over taste heuristics.

---

## 12. Running the audit

**Preflight: before designing**

- Capture brand, real content, audience, core task, existing assets/design tokens and the trust evidence needed.
- Without brand material, generate **no** freely invented product promises/references; label assumptions clearly.
- Actively avoid the default clusters K01–K08; do not pick a counter-uniform.
- Use the font, icon and copy watchlists only as warning lists.

**During implementation**

- For every H1: **copy portability test**.
- For every icon card: check **whether the icon is needed and the content form**.
- For every badge, number and logo: **evidence / real status**.
- For every additional section: **does it add new information?**
- For font, palette and component choices: **why does this suit this particular product?**

**Render audit: after implementation, mandatory**

- Check full screenshots (not just code) on desktop and mobile.
- Compare the page with 2–3 designs from other, earlier projects. Does the same hero geometry, font pairing, palette or card form repeat although the brands differ? → redesign.
- Record CSS/DOM warning signs, but do not replace visual judgement with regex.
- Inspect the mobile version at 320/360 px, tablet, desktop and large desktop; no text overflow or unreadable mockups.
- Check that the page has **at least three clearly recognisable, project-specific decisions** (e.g. a real product graphic, a brand-specific type strategy, a customer-specific information architecture). This is an **internal design gate**, not a scientifically derived metric.

### Audit output per project

```text
ANTI-AI DESIGN AUDIT
BLOCK: 0 required
REWORK: [IDs + concrete location + problem + revised solution]
WARN: [IDs + documented exception if any]
CLUSTER: [K01..K08 + conspicuous feature combination]
IDENTITY: [3 specific design decisions tied to the project]
COPY: [H1 / subline / CTA checked for product specificity]
TRUST: [badges, logos, testimonials and numbers verified]
VISUAL: [viewport checks, screenshots, mobile recomposition]
VERDICT: PASS / REWORK REQUIRED
```

**Acceptance rule:** `PASS` only with `BLOCK = 0`, no unjustified severe cluster and passed content/responsive/accessibility checks. If a screen still looks like a generator template despite the checklist, redesign that area.

---

## 13. No blanket bans: important protective rules

**Do not flag as an AI fault when it makes sense:** `Inter`, `Geist`, `Lucide`, `Heroicons`, `Cards`, `Bento`, `Purple`, `Cream`, `Gradient`, `Centered Hero`, `Serif`, `FAQ`, `Hamburger Menu`, `Tabs`, `Accordion`, `Dashboard Sidebar`, `Breadcrumbs`, `Tables`, `Dark Mode`, `Glassmorphism`.

**Equally no proof of quality:** `Brutalism`, `Asymmetry`, `Huge Typography`, `Cream`, `Terracotta`, `Fraunces`, `Photography`, `Editorial Layout`, `Organic Shapes`, `Animations`. An unusual website is not automatically a good website.

### Legitimate use: examples

- A developer platform uses **Geist** because it is specified in the existing product design system → **KEEP**.
- A shop uses **three equal product cards** because exactly three products are compared directly → **KEEP**.
- An app uses **Sparkles** for a feature that actually exists with a sparkle effect → **KEEP**.
- A culture magazine uses **Fraunces + cream paper** as its documented identity → **KEEP**, as long as the whole K02 preset is not copied uncritically.
- A dashboard app uses **sidebar, tables, status chips** for real data and states → **KEEP**.
- An AI start-up site uses **violet** because it is in the existing brand guide → **KEEP**.

---

## 14. Sources, limits and maintenance

This file operationalises a **research report from November 2026**. Sources and how much weight they carry:

1. [plagio.dev: *Which AI design tells hold up? We measured 247 sites*](https://plagio.dev/blog/ai-design-tells-measured): concrete frequencies; exploratory, not peer-reviewed 247-site sample. Do not read it as a universal "AI detector".
2. [Anthropic: *Improving frontend design through Skills*](https://claude.com/resources/articles/improving-frontend-design-through-skills): documents model defaults (Inter, Roboto, purple gradients; also Space Grotesk as a follow-on default).
3. [The New Yorker: *The A.I.-Design Aesthetic That's Taking Over the Internet* (24 June 2026)](https://www.newyorker.com/culture/infinite-scroll/the-ai-design-aesthetic-thats-taking-over-the-internet): qualitative observations on the cream/terracotta/serif aesthetic.
4. [slop-detect: pattern/scan documentation](https://www.slop-detect.com/docs): operationalised CSS/copy heuristics, no scientific proof of origin.
5. [Goree et al.: *On the Homogenization of Web Design* (CHI 2021, PDF)](https://aux.engineering.ucsc.edu/publications/Goree_Doosti_Crandall_Su-HomogenizationWebDesign-CHI21.pdf): general research finding on web design homogenisation, **not** about generative AI.
6. [W3C: Web Content Accessibility Guidelines 2.2](https://www.w3.org/TR/WCAG22/): binding reference for functional, accessible design; takes precedence over anti-AI style judgements.

**Maintenance:** update sources and date when new research appears; distinguish between observed trends, empirical counts and your own design judgement. Question blanket lists regularly: a substitute font or style that is unusual today can become a generator default tomorrow.

**This document deliberately contains only anti-patterns.** Selection procedures for concrete fonts, palettes, icons, wording and external data sources belong in separate modules. The main `SKILL.md` loads this file as the binding anti-pattern catalogue.
