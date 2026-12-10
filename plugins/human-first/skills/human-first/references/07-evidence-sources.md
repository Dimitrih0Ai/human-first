# Evidence, limits and sources: source excerpt

> From here on: the evidence assessment and source collection of the existing catalogue. Treat studies, vendor analyses and subjective practitioner rules separately; do not generalise frequency figures without checking them.

## Evidence: clusters hold up, single features mislead

The most important study on human detection shows who reliably recognises AI text and how. Five people who frequently write with LLMs themselves classified 300 non-fiction texts (GPT-4o, Claude, o1, including paraphrased and "humanised" ones) with a **hit rate of 92.7 % at around 4 % false alarms**; their majority vote got 299 of 300 right and beat every detector except Pangram. Lay people were at chance level with 56.7 % hits and 51.7 % false alarms ([Russell et al., ACL 2025](https://arxiv.org/html/2501.15654)). The experts relied on vocabulary (53.1 % of justifications), sentence structure (35.9 %), grammar and punctuation (24.8 %), originality (23.7 %) and quotes (22.3 %). Lay people, by contrast, considered elevated vocabulary, flawless grammar and a neutral tone typical of AI; that led to false alarms, because humans make more grammar mistakes than models, and "delve" also appeared in human texts. Expertise here comes from exposure, not training. There is no comparable study for German readers.

Automatic detectors based on low perplexity flagged **61.22 % of human TOEFL essays** as AI, but almost never US students' essays; 89 of 91 TOEFL texts were flagged by at least one of the seven detectors ([Liang et al. 2023](https://arxiv.org/html/2304.02819v3)). Any feature based on predictability or plain language therefore hits non-native speakers, and probably also Easy Language or formulaic administrative texts; PC-WELT reports that detectors classify older newspaper and legal texts as AI ([PC-WELT](https://www.pcwelt.de/?p=2547194)). In German, a classifier trained on Llama texts reached F1 0.95 within its own domain, but only around 0.59 on mixed data ([Irrgang et al.](https://aclanthology.org/2024.konvens-main.27.pdf)): features are model-specific.

Word lists go stale. Wikipedia now marks "delve" as "pre-2025" ([Wikipedia guide](https://wikiless.lunar.icu/wiki/Wikipedia:AIWTW?lang=en)); in arXiv abstracts the word declined noticeably after the public debate in early 2024, while "significant" kept rising ([Geng & Trotta](https://arxiv.org/abs/2502.09606v1)). Kousha and Thelwall, by contrast, found no decline of "delve" and "underscore" in Scopus and PMC up to July 2025 ([Kousha & Thelwall](https://arxiv.org/pdf/2509.09596v2)); the finding depends on the corpus. Readers already penalise the word: abstracts with "delve" in the first sentence were preferred less often (p = 0.023) ([Juzek & Ward](https://arxiv.org/html/2412.11385v1)). The situation with the dash is clearer: since November 2025 it can be switched off in ChatGPT, Opus 5.5 uses it 99 % less than Opus 5, and Gemini 3 Pro already used it less than humans before that ([remio.ai](https://www.remio.ai/post/claude-opus-5-5-writing-tells-changed-but-they-did-not-disappear); [Pangram](https://www.pangram.com/signs-of-ai-writing)). The total number of tells in Opus 5.5 still only fell from 2,666 to 2,548; Gizmodo calls it "whack-a-mole" ([Gizmodo](https://gizmodo.com/this-matters-researchers-identify-thousands-of-new-tells-in-ai-writing-2000820447)). A blogging linguist sums it up: "the tell is the monotony, not the mark" ([Linguistically](https://linguistically.substack.com/p/guilty-by-punctuation)).

Research into causes supports the rule set. Base models write in a human-like way, instruct models do not; larger models do not become more human-like ([Reinhart et al.](https://arxiv.org/html/2410.16107v2)). The popular claim that "delve" comes from the English of Nigerian annotators found no support in the only test: no variety of English uses the focus words particularly often, and Llama 2 Chat is far less "surprised" by AI text than Llama 2 Base ([Juzek & Ward](https://arxiv.org/html/2412.11385v1)). Feedback-tuned models also reduce the content diversity of their co-writers, base models do not ([Padmakumar & He](https://arxiv.org/html/2309.05196v3)), and a replication by Juzek and Ward showed that test subjects preferred outputs with buzzwords, so RLHF can amplify mild rater preferences ([Reuters Institute](https://reutersinstitute.politics.ox.ac.uk/news/how-ai-generated-prose-diverges-human-writing-and-why-it-matters); [arXiv 2508.01930](https://arxiv.org/abs/2508.01930)). The simple formula "AI text is lexically poorer", however, no longer holds: GPT-4.5 writes with more lexical diversity than older models, yet still deviates from humans in all six measured dimensions ([Kendro et al.](https://arxiv.org/abs/2508.00086v1)). Sean Goedecke already considered the ChatGPT house style too deeply ingrained in 2025 to avoid entirely via a system prompt ([Goedecke](https://www.seangoedecke.com/chatgpt-house-style/)). A rule set therefore has to check, not just instruct.

Why ban anything at all if single features prove nothing? Because suspicion has an effect regardless of the truth. People who suspect their counterpart writes with AI consider them less authentic ([t3n on the Cornell study](https://t3n.de/news/wie-wir-alle-ein-bisschen-wie-eine-ki-klingen-1693866/)); 32 % of around 10,000 respondents would trust brands less with AI content, 15 % more ([Bernama on Meltwater/YouGov](https://www.bernama.com/en/news.php?id=2547934)); LinkedIn throttles generic posts ([onlinemarketing.de](https://onlinemarketing.de/social-media-marketing/linkedin-geht-gegen-ai-slop-vor-typische-ki-schreibmuster)). The ban serves the effect on the reader; the evidence column only shows how firmly the feature is tied to AI.

| Feature group | Reliability as an AI hint | Reasoning | Source |
|---|---|---|---|
| Machine markers and chat leftovers (`oaicite`, `turn0search`, "Certainly! Here's", placeholders, watermark remains) | very high | no legitimate human use; but they indicate careless copying rather than AI use as such | [DEJAN](https://dejan.ai/blog/ai-reveal/), [Pangram](https://www.pangram.com/signs-of-ai-writing) |
| Bundles of specific words and constructions | high | experts also detect humanised texts; words occur together (delve plus underscore) | [Russell et al.](https://arxiv.org/html/2501.15654), [Kousha & Thelwall](https://arxiv.org/pdf/2509.09596v2) |
| Grammatical profile (participles, nominalisations, information density) | high for long texts, weak for a single sentence | 93 to 98 % classification on corpora | [Reinhart et al.](https://arxiv.org/html/2410.16107v2) |
| Generic content without detail, homogeneity | medium to high | originality and detail as expert criteria; more durable than word lists | [Russell et al.](https://arxiv.org/html/2501.15654), [Padmakumar & He](https://arxiv.org/html/2309.05196v3) |
| Contrast frames, lists of three, Markdown in plain text | medium | factors of 3 to 12, model-dependent, vendor data | [Pangram](https://www.pangram.com/signs-of-ai-writing) |
| Design defaults (indigo, Inter, icon cards, glass) | medium, only in clusters | Krebs only scores from four patterns on, 5 to 10 % false alarms | [Krebs](https://www.adriankrebs.ch/blog/design-slop/) |
| Image style (high gloss, waxy skin, bokeh) | medium; strong effect on audiences | the style remains when errors disappear | [dbreunig](https://www.dbreunig.com/2025/08/04/the-rise-of-opinionated-models.html), [CX Network](https://www.cxnetwork.com/artificial-intelligence/interviews/ai-generated-images-customer-trust-advertising) |
| Image errors of fine logic (fasteners, vanishing points, shadows) | medium, declining | according to experts, visual cues disappear model after model | [Fast Company](https://www.fastcompany.com/91428173/sora-is-even-fooling-human-deepfake-detectors), [APA](https://apa.at/wp-content/uploads/2026/02/CheatSheet-KI-Inhalte-erkennen.pdf) |
| A single word like "delve" | low on its own | outdated in chat output, also used by humans | [Wikipedia](https://wikiless.lunar.icu/wiki/Wikipedia:AIWTW?lang=en), [Russell et al.](https://arxiv.org/html/2501.15654) |
| The dash on its own | outdated since late 2025 | can be switched off, rare in new models; often still avoided because of how readers perceive it | [remio.ai](https://www.remio.ai/post/claude-opus-5-5-writing-tells-changed-but-they-did-not-disappear), [futurezone](https://futurezone.at/amp/apps/gedankenstriche-chatgpt-weniger-nach-ki-klingen-en-em-dashes/403103160) |
| "As an AI language model", six fingers, letter salad in images, robot voice, music "like in a bottle" | outdated | current models hardly do this any more | [Wikipedia](https://cavac.at/cavacopedia/Wikipedia%3ASigns_of_AI_writing), [imgkey](https://imgkey-com.pages.dev/ai-image-tells/), [APA](https://apa.at/wp-content/uploads/2026/02/CheatSheet-KI-Inhalte-erkennen.pdf), [SunoWatermark](https://sunowatermark.com/blog/how-to-tell-if-music-is-ai-generated/) |
| Flawless grammar, elevated vocabulary, neutral or colourless tone, letter format, conjunctions like "Furthermore", curly quotes | folklore | cause false alarms; modern models tend to be effusive instead | [Russell et al.](https://arxiv.org/html/2501.15654), [softaworks summary](https://github.com/softaworks/agent-toolkit/blob/main/skills/writing-clearly-and-concisely/signs-of-ai-writing.md), [MakeUseOf](https://www.makeuseof.com/wikipedia-best-ai-writing-detection-guide/) |
| "Broetry" one-liners on LinkedIn | folklore as a single feature | a human format since 2017 | [BuzzFeed News](https://www.buzzfeednews.com/article/ryanmac/why-are-these-posts-taking-over-your-linkedin-feed-because) |
| Nominal style in German | weak (derived) | also common in administration and academia; not measured | derived from [Reinhart et al.](https://arxiv.org/html/2410.16107v2) |
| Perplexity detectors | unreliable, unfair | 61 % false alarms for non-native speakers | [Liang et al. 2023](https://arxiv.org/html/2304.02819v3) |

Much remains open. There is no German corpus study of AI favourite words, no peer-reviewed measurement of sentence length variance, no independent frequency measurement for slide layouts and no long-term study following the same features across model generations. A DFG project in Göttingen has been looking for paraphrase "fingerprints" of LLMs in several languages since February 2026; results are pending ([University of Göttingen](https://www.uni-goettingen.de/de/73613.html?id=8087)). The model names and factors for 2026 (Opus 5.5, GPT-6 Astra, GPT-5.6 Sol) come from Graphite, a marketing firm, and are only accessible through secondary sources; Gizmodo advises taking them "with a grain of salt" ([Gizmodo](https://gizmodo.com/this-matters-researchers-identify-thousands-of-new-tells-in-ai-writing-2000820447)).

## Conclusion

The rule set only works if it bans constructions rather than words and gives a direction. Every pure ban list pushes models to the next default: the ban on purple and Inter produced cream with terracotta and Fraunces, the ban on "not just X but Y" produced "more than a X", and the function of the dash is probably migrating to the colon and the fragment (plausible, but not measured). Capital & Compute states the consequence for design: a filter needs a direction, i.e. named colours with roles, typefaces with roles and a layout idea ([Capital & Compute](https://capitalandcompute.net/blog/fix-ai-slop-design/)). For text, the direction is simpler and stricter: every paragraph must contain something only the author can know, i.e. a name, a number, a date, an observation or an opinion with a reason. What passes this test reads as human, even if an AI helped with the wording; what fails it remains AI slop, even if it contains not a single banned word.

For maintenance this means a date stamp per pattern and a review every six months: lexical tells expire within months, structural patterns (antithesis, list of three, participle tail, generic content) and design defaults last longer, technical image errors disappear with every model generation. Because expertise comes from exposure, readers of these texts become more sensitive over time. The bar keeps rising, and in the end the rule set enforces one thing above all: concreteness.

## Sources

### Studies (peer-reviewed or methodologically described preprints)

- Reinhart et al.: [Do LLMs write like humans? Variation in grammatical and rhetorical styles](https://arxiv.org/html/2410.16107v2) (arXiv 2410.16107, PNAS format, 2025)
- Kobak, González-Márquez, Horvát, Lause: [Delving into LLM-assisted writing in biomedical publications through excess vocabulary](https://arxiv.org/pdf/2406.07016) (Science Advances 2025)
- Juzek & Ward: [Why Does ChatGPT "Delve" So Much?](https://arxiv.org/html/2412.11385v1) (COLING 2025)
- Liang et al.: [Monitoring AI-Modified Content at Scale: ChatGPT and AI conference peer reviews](https://arxiv.org/pdf/2403.07183) (ICML 2024)
- Kousha & Thelwall: [How much are LLMs changing the language of academic papers after ChatGPT?](https://arxiv.org/pdf/2509.09596v2) (2025)
- Paech et al.: [Antislop and Slop-Score](https://github.com/sam-paech/slop-score) (arXiv 2510.15061)
- Kendro, Maloney, Jarvis: [Do LLMs produce texts with "human-like" lexical diversity?](https://arxiv.org/abs/2508.00086v1) (International Journal of Applied Linguistics 2025)
- Juzek & Ward: [Follow-up study on RLHF and word preferences](https://arxiv.org/abs/2508.01930) (arXiv 2508.01930, evaluated via a secondary source only)
- Padmakumar & He: [Does Writing with Language Models Reduce Content Diversity?](https://arxiv.org/html/2309.05196v3) (ICLR 2024)
- Russell, Karpinska, Iyyer: [People who frequently use ChatGPT for writing tasks are accurate and robust detectors of AI-generated text](https://arxiv.org/html/2501.15654) (ACL 2025)
- Liang et al.: [GPT detectors are biased against non-native English writers](https://arxiv.org/html/2304.02819v3) (Patterns 2023)
- Geng & Trotta: [Human-LLM Coevolution: Evidence from Academic Writing](https://arxiv.org/abs/2502.09606v1) (preprint 2025)
- Sun et al.: [Idiosyncrasies in Large Language Models](https://arxiv.org/html/2502.12150v2) (ICML 2025)
- Irrgang, Solopova, Zeiler, Kolossa, Nickel: [Features and Detectability of German Texts Generated with Large Language Models](https://aclanthology.org/2024.konvens-main.27.pdf) (KONVENS 2024)
- Anthropic: [Towards Understanding Sycophancy in Language Models](https://www.anthropic.com/research/towards-understanding-sycophancy-in-language-models), paper: [arXiv 2310.13548](https://arxiv.org/html/2310.13548v4) (ICLR 2024)
- University College Cork: [New study reveals that AI cannot fully write like a human](https://www.ucc.ie/en/news/2025/new-study-reveals-that-ai-cannot-fully-write-like-a-human.html) (December 2025)
- Hamilton & Mimno, EMNLP 2026: [Cornell Chronicle on "Elias in the Lighthouse, Again?"](https://news.cornell.edu/node/333804)
- Groh et al.: [Taxonomy for detecting AI-generated images](https://arxiv.org/pdf/2406.08651) (arXiv 2406.08651)
- Kellogg/Northwestern: [Are we any good at spotting AI fakes?](https://insight.kellogg.northwestern.edu/article/are-we-any-good-at-spotting-ai-fakes) and [Hullman Lab, CHI 2025](https://www.hullmanlab.northwestern.edu/paper/2025/06/01/photorealism.html)
- Keck & Stöckl: [When AI lies with charts: misleading infographics in text-to-image](https://pure.fh-ooe.at/en/publications/when-ai-lies-with-charts-misleading-infographics-in-text-to-image/) (AVI 2026)
- University of Göttingen: [DFG project Paraphrase Types](https://www.uni-goettingen.de/de/73613.html?id=8087) (February 2026, no results yet)

### Analyses, surveys and vendor data

- Pangram: [9 Signs of AI Writing](https://www.pangram.com/signs-of-ai-writing), [Signs of AI text (German)](https://www.pangram.com/de/signs-of-ai-writing), [Most common AI phrases (German)](https://www.pangram.com/de/resources/most-common-ai-phrases)
- Graphite via remio.ai: [Claude Opus 5.5 writing tells changed but did not disappear](https://www.remio.ai/post/claude-opus-5-5-writing-tells-changed-but-they-did-not-disappear)
- Gizmodo: ["This matters": researchers identify thousands of new tells in AI writing](https://gizmodo.com/this-matters-researchers-identify-thousands-of-new-tells-in-ai-writing-2000820447)
- Mind Verse: [AI texts, model-typical phrases (German)](https://www.mind-verse.de/news/ki-texte-modelltypische-phrasen-erkennung-1f0d040c4728)
- All-AI.de: [ChatGPT, Claude and AI slop features (German)](https://www.all-ai.de/news/news26top/chatgpt-claude-ki-slop-merkmale)
- Originality.ai: [AI content published on LinkedIn](https://originality.ai/blog/ai-content-published-linkedin)
- t3n: [Pangram analysis: more than 40 percent of LinkedIn posts AI-generated (German)](https://t3n.de/news/laut-pangram-analyse-mehr-als-40-prozent-der-posts-auf-linkedin-sind-ki-generiert-1752464/)
- Adrian Krebs: [Design Slop Report](https://www.adriankrebs.ch/design-slop-report.html) and [blog: Scoring Show HN submissions for AI design patterns](https://www.adriankrebs.ch/blog/design-slop/)
- Black Enterprise on CV Genius: [Hiring managers reject AI-generated job applications](https://www.blackenterprise.com/hiring-managers-reject-ai-generated-job-applications/amp/)
- TechIntelPro on Canva: [AI can design slides but can't fix stage fright](https://techintelpro.com/news/ai/enterprise-ai/ai-can-design-slides-but-cant-fix-stage-fright-canva-study-finds)
- Bernama on Meltwater and YouGov: [Trust in the Age of Generative AI](https://www.bernama.com/en/news.php?id=2547934)
- CX Network on Getty Images VisualGPS: [AI-generated images and customer trust](https://www.cxnetwork.com/artificial-intelligence/interviews/ai-generated-images-customer-trust-advertising)
- NIQ: [Consumer attitudes toward AI-generated ads](https://nielseniq.com/global/en/news-center/2024/niq-research-uncovers-hidden-consumer-attitudes-toward-ai-generated-ads/)
- Flitto DataLab: [Orange and teal color bias](https://datalab.flitto.com/en/company/blog/this-orange-and-teal-color-bias-shouts-that-your-image-was-ai-generated/)

### Guides, rule catalogues and vendor notes

- Wikipedia: Signs of AI writing, read via [Wikiless](https://wikiless.lunar.icu/wiki/Wikipedia:AIWTW?lang=en) and [cavac.at](https://cavac.at/cavacopedia/Wikipedia%3ASigns_of_AI_writing); summaries: [softaworks](https://github.com/softaworks/agent-toolkit/blob/main/skills/writing-clearly-and-concisely/signs-of-ai-writing.md), [MakeUseOf](https://www.makeuseof.com/wikipedia-best-ai-writing-detection-guide/), [Blake Stockton](https://www.blakestockton.com/p/takeaways-from-wikipedias-signs-of-ai-writing-2), [HumanizeAI](https://humanizeai.com/blog/wikipedias-signs-of-ai-writing-list-plus-a-prompt-you-can-turn-into-a-skill/)
- [tropes.fyi directory](https://tropes.fyi/directory)
- [claudisms.ai](https://claudisms.ai/)
- Here Forward: [Lose the AI accent](https://www.hereforward.ai/learn/ai-tells)
- [aismells: Emphasis Epidemic](https://aismells.pages.dev/emphasis-epidemic.html)
- Anthropic: [Prompting for frontend aesthetics](https://platform.claude.com/cookbook/coding-prompting-for-frontend-aesthetics) and [frontend-design skill](https://www.mintlify.com/anthropics/skills/reference/frontend-design)
- OpenAI: [Designing delightful frontends with GPT-5.4](https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4) and [Expanding on sycophancy](https://openai.com/index/expanding-on-sycophancy/)
- [Impeccable anti-patterns](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns)
- ux-skill: [Anti AI slop ban list](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) and [How to detect AI slop in your design](https://github.com/Laith0003/ux-skill/wiki/How-to-detect-AI-slop-in-your-design)
- [get-design-done anti-pattern catalogue](https://cdn.jsdelivr.net/npm/@hegemonart/get-design-done@1.60.4/reference/anti-patterns.md)
- [Hallmark anti-patterns (summary)](https://instagit.com/Nutlope/hallmark/hallmark-anti-patterns-detected/)
- [APA cheat sheet: detecting AI content (German)](https://apa.at/wp-content/uploads/2026/02/CheatSheet-KI-Inhalte-erkennen.pdf)
- [BSI: Deepfakes](https://bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Kuenstliche-Intelligenz/Deepfakes/deepfakes.html)
- [Mimikama: 5 tips on AI images (German)](https://www.mimikama.org/5-tipps-wie-erkenne-ich-ki-generierte-bilder)

### Text: press, essays and practice

- t3n (German): [Detecting AI texts: stock phrases, buzzwords, dashes](https://t3n.de/news/ki-texte-erkennen-floskeln-buzzwords-gedankenstriche-chatgpt-1745388/), [Detecting AI texts: ChatGPT and Claude phrases](https://t3n.de/news/ki-texte-erkennen-chatgpt-claude-phrasen-1766310/), [Dash, stock phrases, structure](https://t3n.de/news/ki-texte-erkennen-gedankenstrich-floskeln-struktur-1736947/), [How we all sound a bit like an AI](https://t3n.de/news/wie-wir-alle-ein-bisschen-wie-eine-ki-klingen-1693866/), [AI and quotation marks](https://t3n.de/news/gemini-copilot-gpt5-ki-anfuhrungszeichen-1701473/)
- [PC-WELT: detecting AI texts (German)](https://www.pcwelt.de/?p=2547194)
- [GIGA: stock phrases in ChatGPT texts (German)](https://www.giga.de/artikel/mit-diesen-floskeln-lassen-sich-chatgpt-ki-texte-erkennen/)
- [gradually.ai: detecting AI text (German)](https://www.gradually.ai/ki-text-erkennen/)
- [OMR Education: spotting AI slop in texts (German)](https://omr.com/de/education/articles/wie-du-ki-slop-in-texten-erkennst)
- [onlinemarketing.de: LinkedIn cracks down on AI slop (German)](https://onlinemarketing.de/social-media-marketing/linkedin-geht-gegen-ai-slop-vor-typische-ki-schreibmuster)
- [HR WORKS: AI cover letters (German)](https://www.hrworks.de/news/ki-bewerbungsschreiben/)
- [futurezone: dashes in ChatGPT (German)](https://futurezone.at/amp/apps/gedankenstriche-chatgpt-weniger-nach-ki-klingen-en-em-dashes/403103160)
- [Oliver Bendel: AI and German spelling (German)](https://www.robophilosophy.com/?p=4134)
- [Daniel Goldstein, Sprachlupe (German)](https://www.pressenza.com/de/2024/09/sprachlupe-so-kann-chatgpt-schreiben-ohne-zu-denken/)
- [Müller & Fürstenberg, LMU: Der Sprachgebrauchsautomat (German)](https://epub.ub.uni-muenchen.de/126944/1/Der_Sprachsgebrauchsautomat.pdf)
- [Decrypt: 5 biggest tells something was written by AI](https://decrypt.co/348923/5-biggest-tells-something-written-ai)
- [TechCrunch: OpenAI says it's fixed ChatGPT's em dash problem](https://www.techcrunch.com/2025/11/14/openai-says-its-fixed-chatgpts-em-dash-problem/)
- [Linguistically: Guilty by Punctuation](https://linguistically.substack.com/p/guilty-by-punctuation)
- [Colin Gorrie, Dead Language Society: Rhetorical analysis of AI](https://www.deadlanguagesociety.com/p/rhetorical-analysis-ai)
- [Sean Goedecke: ChatGPT house style](https://www.seangoedecke.com/chatgpt-house-style/)
- [paddo.dev: The voice drifts back](https://paddo.dev/blog/the-voice-drifts-back/)
- [LessWrong: Why do LLMs so often say "It's not an X, it's a Y"?](https://www.lesswrong.com/posts/RzPXywNbsRCss3Swy/why-do-llms-so-often-say-it-s-not-an-x-it-s-a-y)
- [Reuters Institute: How AI-generated prose diverges from human writing](https://reutersinstitute.politics.ox.ac.uk/news/how-ai-generated-prose-diverges-human-writing-and-why-it-matters)
- Hacker News: [The load-bearing vocabulary of Claude](https://news.ycombinator.com/item?id=49461817), [How to stop Claude from saying load-bearing](https://news.ycombinator.com/item?id=48905248)
- OpenAI Community: [Markdown when copying](https://community.openai.com/t/bad-chatgpt-s-markdown-in-copy-paste-working-solution/1405669), [Metadata tags in output](https://community.openai.com/t/unexpected-metadata-tags-appear-in-gpt-response-output/1264070)
- [DEJAN: AI reveal (turn0search markers)](https://dejan.ai/blog/ai-reveal/)
- [Topo: AI words to avoid in sales outreach](https://www.topo.io/blog/the-most-common-ai-words-to-avoid-in-sales-outreach-and-what-to-use-instead)
- [Lilach Bullock: AI-written emails getting ignored](https://www.lilachbullock.com/ai-written-emails-getting-ignored/)
- [UC Strategies: a recruiter on ChatGPT CVs](https://ucstrategies.com/news/im-a-recruiter-and-this-one-detail-tells-me-your-resume-was-written-by-chatgpt/)
- [BuzzFeed News: Broetry on LinkedIn](https://www.buzzfeednews.com/article/ryanmac/why-are-these-posts-taking-over-your-linkedin-feed-because) and [Boing Boing, December 2017](https://boingboing.net/2017/12/07/broetry-is-the-perfect-bloggin.html)
- [Jeff Su: Your AI presentations look great but say nothing](https://www.jeffsu.org/your-ai-presentations-look-great-but-say-nothing.md)

### Design: websites, UI, slides, charts

- [Alan West, DEV: Blame Tailwind's indigo-500](https://dev.to/alanwest/why-every-ai-built-website-looks-the-same-blame-tailwinds-indigo-500-3h2p)
- [prg.sh: Why your AI keeps building the same purple gradient website](https://prg.sh/ramblings/Why-Your-AI-Keeps-Building-the-Same-Purple-Gradient-Website)
- [Utsubo: Built with AI trust signals 2026](https://www.utsubo.com/blog/built-with-ai-trust-signals-2026)
- [Fountain Institute: Signs of vibe-coded UI](https://www.thefountaininstitute.com/blog/signs-vibe-coded-ui)
- [Kosta Canatselis: Spot the slop](https://world.hey.com/kostac/spot-the-slop-a-ui-designer-s-guide-to-fixing-ai-defaults-4c448c9c)
- [Capital & Compute: Fix AI slop design](https://capitalandcompute.net/blog/fix-ai-slop-design/)
- [925Studios: AI slop design tells](https://www.925studios.co/blog/ai-slop-design-tells)
- [Ask HN: How can you tell a site is vibe coded?](https://news.ycombinator.com/item?id=49290499)
- [YC design review (summary)](https://videohighlight.com/v/DNSXlBmukck)
- [Northeast Times after The New Yorker: AI design tools are making every website look the same](https://northeasttimes.com/2026/07/31/ai-design-tools-are-making-every-website-look-the-same/)
- [MotherDuck: Vibecoding dashboards best practices](https://motherduck.com/blog/vibecoding-dashboards-best-practices/)
- [Moda: Why AI slide tools produce generic output](https://moda.app/blog/ai-slide-tools-generic-output)
- [Plus AI: How to make AI slides that don't look like AI slop](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop)
- [Alai: Make AI slides look designer-made](https://getalai.com/blog/make-ai-slides-look-designer-made)
- [Gamma: Presentations that don't look AI-generated](https://gamma.app/explore/content/guides/what-ai-makes-presentations-that-dont-look-ai-generated)
- [SiliconANGLE: Gamma revamps platform to look more human](https://siliconangle.com/2026/10/06/exclusive-gamma-revamps-presentation-platform-to-make-output-look-more-human/)
- [Beautiful.ai: Design rules for AI slides](https://www.beautiful.ai/blog/ai-can-build-slides-fast--but-great-presentations-still-need-design-rules)
- [SlideGenius: Copilot PowerPoint limitations](https://www.slidegenius.com/blog/copilot/copilot-powerpoint-limitations)
- [Carta: GPT-5 chart crimes](https://carta.com/data/linkedin-gpt5-chart-crimes-still-exists/)
- [Venngage: AI slop in design](https://venngage.com/blog/ai-slop-in-design/)
- [Mika Reyes: How to spot AI-made graphic design and posters](https://mikareyes.com/ai/how-to-spot-ai-made-graphic-design-and-posters.md)
- [DEV: Why GPT Image 2 infographics often look AI-generated](https://dev.to/jacob_is_surfing/why-gpt-image-2-infographics-often-look-ai-generated-2eeh)

### Images, logos, video, audio, music

- [dbreunig: The rise of opinionated models](https://www.dbreunig.com/2025/08/04/the-rise-of-opinionated-models.html)
- [Scripps News: Real vs fake](https://www.scrippsnews.com/politics/disinformation-desk/real-vs-fake-can-you-spot-ai-generated-images)
- [Visual Movements: AI-generated](https://visual-movements.pages.dev/movements/ai-generated/)
- [Kompozy: The AI aesthetic design language](https://kompozy.io/guides/the-ai-aesthetic-design-language)
- [Eye Magazine: Ultra-process](https://www.eyemagazine.com/feature/article/ultra-process)
- [Popular AI: ChatGPT's piss filter](https://www.popularai.org/p/chatgpts-piss-filter-why-ai-images)
- [Know Your Meme: AI Art Becoming Yellow](https://knowyourmeme.com/memes/ai-art-becoming-yellow)
- [TechRadar: Yellow tint in ChatGPT images](https://www.techradar.com/ai-platforms-assistants/chatgpt/tired-of-that-yellow-tint-in-chatgpt-images-heres-how-to-fix-it-with-simple-color-correction)
- [NBC News: Viral AI art trends](https://www.nbcnews.com/tech/tech-news/viral-ai-made-art-trends-artists-concerns-rcna201448)
- [Creative Boom: #StarterPackNoAI](https://www.creativeboom.com/news/illustrators-spearhead-fightback-against-ai-dolls-with-starterpacknoai-trend/)
- [Creative Bloq: AI Pixar pet posters](https://creativebloq.com/news/ai-pixar-pet-posters)
- [iA: AI art is the new stock image](https://ia.net/topics/ai-art-is-the-new-stock-image)
- [Reuters Institute: What's wrong with robots](https://reutersinstitute.politics.ox.ac.uk/news/whats-wrong-robots-oxford-researcher-explains-how-we-can-better-illustrate-ai-news-stories)
- [Adam Geitgey: Awful AI stock photos](https://medium.com/@ageitgey/the-real-scandal-of-ai-awful-stock-photos-456633b9b0fc)
- [t3n: AI images, avoiding slop (German)](https://t3n.de/news/ki-bilder-social-media-anleitung-slop-vermeiden-1760151/)
- [Fast Company: Sora is fooling deepfake detectors](https://www.fastcompany.com/91428173/sora-is-even-fooling-human-deepfake-detectors)
- [imgkey: AI image tells](https://imgkey-com.pages.dev/ai-image-tells/)
- [Notebookcheck: Nano Banana Pro experiment](https://www.notebookcheck.net/Nano-Banana-Pro-experiment-How-to-recognize-AI-with-the-naked-eye.1203358.0.html)
- [PetaPixel: Three ways to spot a fake AI photo](https://petapixel.com/2025/07/23/three-ways-to-spot-a-fake-ai-generated-photo/)
- [Renderforest: Will my AI logo be unique?](https://www.renderforest.com/blog/will-my-ai-logo-be-unique)
- [A.V. Club: How to identify AI videos](https://www.avclub.com/great-job-internet-learn-how-to-identify-ai-videos)
- [Mashable via Yahoo: 9 ways to spot AI-generated video](https://tech.yahoo.com/ai/articles/9-ways-spot-ai-generated-091000786.html)
- [Africa Check via The Citizen: Veo 3](https://www.citizen.co.za/network-news/lnn/article/guide-how-to-tell-if-a-video-was-made-with-googles-new-state-of-the-art-veo-3/)
- [TechRadar: Spotting Sora 2 videos](https://www.techradar.com/ai-platforms-assistants/openai/can-we-really-tell-whats-made-by-sora-2-11-tips-to-help-spot-ai-generated-video)
- [TechCabal: How to tell if a video is AI-generated](https://techcabal.com/2026/03/12/how-to-tell-if-a-video-is-ai-generated/)
- [Popular Science: How to spot AI-generated video](https://www.popsci.com/diy/how-to-spot-ai-generated-video/)
- [Nielsen Norman Group: AI ads](https://www.nngroup.com/articles/ai-ad/)
- [TechRadar: McDonald's pulls AI Christmas ad](https://www.techradar.com/ai-platforms-assistants/mcdonalds-pulls-ai-generated-christmas-ad-after-backlash-over-soulless-visuals-and-holiday-chaos)
- [Let's Data Science: Avatar blinking](https://letsdatascience.com/news/ai-video-avatars-exhibit-unnatural-blinking-patterns-616d198a)
- [Lilach Bullock: Why AI videos look and sound off](https://www.lilachbullock.com/why-ai-generated-videos-look-sound-off/)
- [Percify: AI avatar fails](https://percify.io/blog/ai-avatar-fails-this-2026-guide-outperforms-synthesia)
- [Guildhawk: Spot an avatar](https://guildhawk.com/blog/how-to-spot-an-avatar-from-a-real-human)
- [Async/Podcastle: How to tell if audio is AI-generated](https://async.com/blog/how-to-tell-if-audio-is-ai-generated/)
- [Simon Willison: NotebookLM Audio Overview](https://feeds.simonwillison.net/2024/Sep/29/notebooklm-audio-overview/)
- [Spyglass: NotebookLM podcasts](https://spyglass.org/notebookllm-podcasts/)
- [heise: babble podcast (German)](https://heise.de/-9971881)
- [TechCrunch: NotebookLM hosts](https://techcrunch.com/2025/01/14/googles-notebooklm-had-to-teach-its-ai-podcast-hosts-not-to-act-annoyed-at-humans)
- [AP via NBC Los Angeles: AI-generated songs](https://www.nbclosangeles.com/news/national-international/ai-generated-song-things-to-check/3757782/)
- [r/SunoAI: Overly used phrases](https://axebps-redlib.hf.space/r/SunoAI/comments/1dhh61w/list_of_overly_used_phrases_in_the_generated)
- [Jack Righteous: Shimmer and hiss in Suno](https://jackrighteous.com/blogs/guides-using-suno-ai-music-creation/reduce-ai-music-noise-fix-shimmer-hiss-in-suno-ai)
- [SunoWatermark: How to tell if music is AI-generated](https://sunowatermark.com/blog/how-to-tell-if-music-is-ai-generated/)
