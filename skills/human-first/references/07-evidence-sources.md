# Belege, Grenzen und Quellen – Quellenauszug

    > Ab hier steht die Evidenzbewertung und Quellensammlung des bestehenden Katalogs. Studien, Anbieteranalysen und subjektive Praxisregeln separat behandeln; Häufigkeitszahlen nicht ohne Prüfung verallgemeinern.

    ## Belege: Häufungen tragen, Einzelmerkmale täuschen

Die wichtigste Studie zur menschlichen Erkennung zeigt, wer KI-Text sicher erkennt und woran. Fünf Personen, die selbst häufig mit LLMs schreiben, erkannten 300 Sachtexte (GPT-4o, Claude, o1, auch paraphrasiert und „humanisiert“) mit einer **Trefferquote von 92,7 % bei rund 4 % Fehlalarmen**; ihre Mehrheitsentscheidung lag bei 299 von 300 richtig und schlug alle Detektoren außer Pangram. Laien lagen mit 56,7 % Treffern und 51,7 % Fehlalarmen auf Zufallsniveau ([Russell et al., ACL 2025](https://arxiv.org/html/2501.15654)). Die Experten stützten sich auf Wortschatz (53,1 % der Begründungen), Satzbau (35,9 %), Grammatik und Zeichensetzung (24,8 %), Originalität (23,7 %) und Zitate (22,3 %). Laien dagegen hielten gehobene Wörter, fehlerfreie Grammatik und neutralen Ton für KI-typisch; das führte zu Fehlalarmen, denn Menschen machen mehr Grammatikfehler als Modelle, und „delve“ tauchte auch in menschlichen Texten auf. Expertise entsteht hier durch Gewöhnung, nicht durch Schulung. Für deutsche Leser gibt es keine vergleichbare Studie.

Automatische Detektoren auf Basis geringer Perplexität markierten **61,22 % menschlicher TOEFL-Aufsätze** als KI, US-Schüleraufsätze dagegen fast nie; 89 von 91 TOEFL-Texten wurden von mindestens einem der sieben Detektoren beanstandet ([Liang et al. 2023](https://arxiv.org/html/2304.02819v3)). Jedes Merkmal, das auf Vorhersagbarkeit oder schlichter Sprache beruht, trifft also Nicht-Muttersprachler und vermutlich auch Leichte Sprache oder formelhafte Verwaltungstexte; PC-WELT berichtet, dass Detektoren ältere Zeitungs- und Rechtstexte als KI einstufen ([PC-WELT](https://www.pcwelt.de/?p=2547194)). Im Deutschen erkannte ein auf Llama-Texte trainierter Klassifikator im eigenen Bereich mit F1 0,95, auf gemischten Daten nur noch mit rund 0,59 ([Irrgang et al.](https://aclanthology.org/2024.konvens-main.27.pdf)): Merkmale sind modellspezifisch.

Wortlisten veralten. Wikipedia markiert „delve“ inzwischen als „pre-2025“ ([Wikipedia-Leitfaden](https://wikiless.lunar.icu/wiki/Wikipedia:AIWTW?lang=en)); in arXiv-Abstracts ging das Wort nach der öffentlichen Debatte Anfang 2024 deutlich zurück, während „significant“ weiter stieg ([Geng & Trotta](https://arxiv.org/abs/2502.09606v1)). Kousha und Thelwall fanden in Scopus und PMC dagegen bis Juli 2025 keinen Rückgang von „delve“ und „underscore“ ([Kousha & Thelwall](https://arxiv.org/pdf/2509.09596v2)); der Befund hängt also vom Korpus ab. Leser bestrafen das Wort bereits: Abstracts mit „delve“ im ersten Satz wurden seltener bevorzugt (p = 0,023) ([Juzek & Ward](https://arxiv.org/html/2412.11385v1)). Beim Gedankenstrich ist die Lage klarer: Seit November 2025 lässt er sich bei ChatGPT abschalten, Opus 5.5 nutzt ihn 99 % seltener als Opus 5, Gemini 3 Pro schon vorher seltener als Menschen ([remio.ai](https://www.remio.ai/post/claude-opus-5-5-writing-tells-changed-but-they-did-not-disappear); [Pangram](https://www.pangram.com/signs-of-ai-writing)). Die Gesamtzahl der Tells sank bei Opus 5.5 dennoch nur von 2.666 auf 2.548; Gizmodo nennt das „whack-a-mole“ ([Gizmodo](https://gizmodo.com/this-matters-researchers-identify-thousands-of-new-tells-in-ai-writing-2000820447)). Ein Blog-Linguist bringt es auf den Punkt: „the tell is the monotony, not the mark“ ([Linguistically](https://linguistically.substack.com/p/guilty-by-punctuation)).

Ursachenforschung stützt das Regelwerk. Base-Modelle schreiben menschenähnlich, Instruct-Modelle nicht; größere Modelle werden nicht menschenähnlicher ([Reinhart et al.](https://arxiv.org/html/2410.16107v2)). Die beliebte These, „delve“ stamme aus dem Englisch nigerianischer Annotatoren, fand im einzigen Test keine Stütze: Keine Varietät des Englischen nutzt die Fokuswörter besonders häufig, und Llama 2 Chat ist von KI-Text weit weniger „überrascht“ als Llama 2 Base ([Juzek & Ward](https://arxiv.org/html/2412.11385v1)). Feedback-getunte Modelle senken zudem die inhaltliche Vielfalt ihrer Mitschreibenden, Basismodelle nicht ([Padmakumar & He](https://arxiv.org/html/2309.05196v3)), und eine Replikation von Juzek und Ward zeigte, dass Testpersonen Ausgaben mit Buzzwords bevorzugten, RLHF also milde Rater-Vorlieben verstärken kann ([Reuters Institute](https://reutersinstitute.politics.ox.ac.uk/news/how-ai-generated-prose-diverges-human-writing-and-why-it-matters); [arXiv 2508.01930](https://arxiv.org/abs/2508.01930)). Die einfache Formel „KI-Text ist lexikalisch ärmer“ stimmt dagegen nicht mehr: GPT-4.5 schreibt lexikalisch vielfältiger als ältere Modelle, weicht aber in allen sechs gemessenen Dimensionen trotzdem vom Menschen ab ([Kendro et al.](https://arxiv.org/abs/2508.00086v1)). Sean Goedecke hielt den ChatGPT-Hausstil schon 2025 für zu tief verankert, um ihn per Systemprompt ganz zu vermeiden ([Goedecke](https://www.seangoedecke.com/chatgpt-house-style/)). Ein Regelwerk muss also prüfen statt nur anweisen.

Warum dann überhaupt verbieten, wenn Einzelmerkmale nichts beweisen? Weil der Verdacht wirkt, unabhängig von der Wahrheit. Wer vermutet, dass das Gegenüber mit KI schreibt, hält es für weniger authentisch ([t3n zur Cornell-Studie](https://t3n.de/news/wie-wir-alle-ein-bisschen-wie-eine-ki-klingen-1693866/)); 32 % von rund 10.000 Befragten würden Marken bei KI-Inhalten weniger vertrauen, 15 % mehr ([Bernama über Meltwater/YouGov](https://www.bernama.com/en/news.php?id=2547934)); LinkedIn drosselt generische Posts ([onlinemarketing.de](https://onlinemarketing.de/social-media-marketing/linkedin-geht-gegen-ai-slop-vor-typische-ki-schreibmuster)). Das Verbot dient der Wirkung beim Leser, die Belegspalte zeigt nur, wie fest die Zuordnung zur KI steht.

| Merkmalsgruppe | Verlässlichkeit als KI-Hinweis | Begründung | Quelle |
|---|---|---|---|
| Maschinenmarker und Chat-Reste (`oaicite`, `turn0search`, „Certainly! Here's“, Platzhalter, Wasserzeichenreste) | sehr hoch | kein legitimer menschlicher Gebrauch; zeigen aber eher unachtsames Kopieren als KI-Nutzung an sich | [DEJAN](https://dejan.ai/blog/ai-reveal/), [Pangram](https://www.pangram.com/signs-of-ai-writing) |
| Bündel spezifischer Wörter und Konstruktionen | hoch | Experten erkennen auch humanisierte Texte; Wörter treten gemeinsam auf (delve plus underscore) | [Russell et al.](https://arxiv.org/html/2501.15654), [Kousha & Thelwall](https://arxiv.org/pdf/2509.09596v2) |
| Grammatikprofil (Partizipien, Nominalisierungen, Informationsdichte) | hoch bei viel Text, schwach im Einzelsatz | 93 bis 98 % Klassifikation auf Korpora | [Reinhart et al.](https://arxiv.org/html/2410.16107v2) |
| Generischer Inhalt ohne Details, Homogenität | mittel bis hoch | Originalität und Details als Expertenkriterium; dauerhafter als Wortlisten | [Russell et al.](https://arxiv.org/html/2501.15654), [Padmakumar & He](https://arxiv.org/html/2309.05196v3) |
| Kontrastrahmen, Dreierreihen, Markdown in Klartext | mittel | Faktoren 3 bis 12, modellabhängig, Anbieterdaten | [Pangram](https://www.pangram.com/signs-of-ai-writing) |
| Design-Defaults (Indigo, Inter, Icon-Karten, Glas) | mittel, nur in Häufung | Krebs wertet erst ab vier Mustern, 5 bis 10 % Fehlalarme | [Krebs](https://www.adriankrebs.ch/blog/design-slop/) |
| Bildstil (Hochglanz, Wachshaut, Bokeh) | mittel; stark in der Wirkung auf Publikum | Stil bleibt, wenn Fehler verschwinden | [dbreunig](https://www.dbreunig.com/2025/08/04/the-rise-of-opinionated-models.html), [CX Network](https://www.cxnetwork.com/artificial-intelligence/interviews/ai-generated-images-customer-trust-advertising) |
| Bildfehler der Feinlogik (Verschlüsse, Fluchtpunkte, Schatten) | mittel, sinkend | laut Experten verschwinden visuelle Hinweise Modell für Modell | [Fast Company](https://www.fastcompany.com/91428173/sora-is-even-fooling-human-deepfake-detectors), [APA](https://apa.at/wp-content/uploads/2026/02/CheatSheet-KI-Inhalte-erkennen.pdf) |
| Einzelwort wie „delve“ | niedrig allein | veraltet in Chat-Ausgaben, kommt auch bei Menschen vor | [Wikipedia](https://wikiless.lunar.icu/wiki/Wikipedia:AIWTW?lang=en), [Russell et al.](https://arxiv.org/html/2501.15654) |
| Gedankenstrich allein | veraltet seit Ende 2025 | abschaltbar, bei neuen Modellen selten; trotzdem im Vault verboten wegen Lesereindruck | [remio.ai](https://www.remio.ai/post/claude-opus-5-5-writing-tells-changed-but-they-did-not-disappear), [futurezone](https://futurezone.at/amp/apps/gedankenstriche-chatgpt-weniger-nach-ki-klingen-en-em-dashes/403103160) |
| „As an AI language model“, sechs Finger, Buchstabensalat im Bild, Roboterstimme, Musik „wie in der Flasche“ | veraltet | aktuelle Modelle machen das kaum noch | [Wikipedia](https://cavac.at/cavacopedia/Wikipedia%3ASigns_of_AI_writing), [imgkey](https://imgkey-com.pages.dev/ai-image-tells/), [APA](https://apa.at/wp-content/uploads/2026/02/CheatSheet-KI-Inhalte-erkennen.pdf), [SunoWatermark](https://sunowatermark.com/blog/how-to-tell-if-music-is-ai-generated/) |
| Fehlerfreie Grammatik, gehobener Wortschatz, neutraler oder farbloser Ton, Briefformat, Konjunktionen wie „Furthermore“, geschwungene Anführungszeichen | Folklore | erzeugen Fehlalarme; moderne Modelle sind eher überschwänglich | [Russell et al.](https://arxiv.org/html/2501.15654), [softaworks-Zusammenfassung](https://github.com/softaworks/agent-toolkit/blob/main/skills/writing-clearly-and-concisely/signs-of-ai-writing.md), [MakeUseOf](https://www.makeuseof.com/wikipedia-best-ai-writing-detection-guide/) |
| Broetry-Einzeiler auf LinkedIn | Folklore als Einzelmerkmal | menschliches Format seit 2017 | [BuzzFeed News](https://www.buzzfeednews.com/article/ryanmac/why-are-these-posts-taking-over-your-linkedin-feed-because) |
| Nominalstil im Deutschen | schwach (Ableitung) | auch in Verwaltung und Wissenschaft üblich; nicht gemessen | Ableitung aus [Reinhart et al.](https://arxiv.org/html/2410.16107v2) |
| Perplexitäts-Detektoren | unzuverlässig, unfair | 61 % Fehlalarme bei Nicht-Muttersprachlern | [Liang et al. 2023](https://arxiv.org/html/2304.02819v3) |

Offen bleibt vieles. Es gibt keine deutsche Korpusstudie zu KI-Lieblingswörtern, keine Peer-Review-Messung der Satzlängenvarianz, keine unabhängige Häufigkeitsmessung für Folien-Layouts und keine Langzeitstudie, die dieselben Merkmale über Modellgenerationen verfolgt. Ein DFG-Projekt in Göttingen sucht seit Februar 2026 nach Paraphrase-„Fingerabdrücken“ von LLMs in mehreren Sprachen, Ergebnisse stehen aus ([Uni Göttingen](https://www.uni-goettingen.de/de/73613.html?id=8087)). Die Modellnamen und Faktoren für 2026 (Opus 5.5, GPT-6 Astra, GPT-5.6 Sol) stammen von Graphite, einer Marketingfirma, und sind nur über Sekundärquellen zugänglich; Gizmodo rät, sie „with a grain of salt“ zu nehmen ([Gizmodo](https://gizmodo.com/this-matters-researchers-identify-thousands-of-new-tells-in-ai-writing-2000820447)).

## Fazit

Das Regelwerk funktioniert nur, wenn es Konstruktionen statt Wörter verbietet und eine Richtung vorgibt. Jede reine Bannliste schiebt Modelle zum nächsten Standard: Aus dem Verbot von Lila und Inter wurde Creme mit Terrakotta und Fraunces, aus dem Verbot von „not just X but Y“ wurde „more than a X“, und die Funktion des Gedankenstrichs wandert vermutlich in Doppelpunkt und Fragment (plausibel, aber nicht gemessen). Capital & Compute formuliert die Konsequenz für Design: Ein Filter braucht eine Richtung, also benannte Farben mit Rollen, Schriften mit Rollen und eine Layoutidee ([Capital & Compute](https://capitalandcompute.net/blog/fix-ai-slop-design/)). Für Text ist die Richtung schlichter und strenger: Jeder Absatz muss etwas enthalten, das nur der Autor wissen kann, also einen Namen, eine Zahl, ein Datum, eine Beobachtung oder eine Meinung mit Begründung. Was diesen Test besteht, wirkt menschlich, selbst wenn eine KI beim Formulieren geholfen hat; was ihn nicht besteht, bleibt KI-Slop, auch wenn kein einziges Bannwort darin vorkommt.

Für die Pflege des Vaults folgt daraus ein Datumsstempel pro Muster und eine halbjährliche Durchsicht: Lexikalische Tells verfallen innerhalb von Monaten, strukturelle Muster (Antithese, Dreierreihe, Partizip-Nachsatz, generischer Inhalt) und Design-Defaults halten länger, technische Bildfehler verschwinden mit jeder Modellgeneration. Weil Expertise durch Gewöhnung entsteht, werden die Leser dieser Texte mit der Zeit selbst empfindlicher. Die Messlatte steigt also, und das Regelwerk erzwingt am Ende vor allem eines: Konkretheit.

## Quellen

### Studien (Peer Review oder methodisch beschriebenes Preprint)

- Reinhart et al.: [Do LLMs write like humans? Variation in grammatical and rhetorical styles](https://arxiv.org/html/2410.16107v2) (arXiv 2410.16107, PNAS-Format, 2025)
- Kobak, González-Márquez, Horvát, Lause: [Delving into LLM-assisted writing in biomedical publications through excess vocabulary](https://arxiv.org/pdf/2406.07016) (Science Advances 2025)
- Juzek & Ward: [Why Does ChatGPT „Delve“ So Much?](https://arxiv.org/html/2412.11385v1) (COLING 2025)
- Liang et al.: [Monitoring AI-Modified Content at Scale: ChatGPT and AI conference peer reviews](https://arxiv.org/pdf/2403.07183) (ICML 2024)
- Kousha & Thelwall: [How much are LLMs changing the language of academic papers after ChatGPT?](https://arxiv.org/pdf/2509.09596v2) (2025)
- Paech et al.: [Antislop und Slop-Score](https://github.com/sam-paech/slop-score) (arXiv 2510.15061)
- Kendro, Maloney, Jarvis: [Do LLMs produce texts with „human-like“ lexical diversity?](https://arxiv.org/abs/2508.00086v1) (International Journal of Applied Linguistics 2025)
- Juzek & Ward: [Folgestudie zu RLHF und Wortpräferenzen](https://arxiv.org/abs/2508.01930) (arXiv 2508.01930, nur über Sekundärquelle ausgewertet)
- Padmakumar & He: [Does Writing with Language Models Reduce Content Diversity?](https://arxiv.org/html/2309.05196v3) (ICLR 2024)
- Russell, Karpinska, Iyyer: [People who frequently use ChatGPT for writing tasks are accurate and robust detectors of AI-generated text](https://arxiv.org/html/2501.15654) (ACL 2025)
- Liang et al.: [GPT detectors are biased against non-native English writers](https://arxiv.org/html/2304.02819v3) (Patterns 2023)
- Geng & Trotta: [Human-LLM Coevolution: Evidence from Academic Writing](https://arxiv.org/abs/2502.09606v1) (Preprint 2025)
- Sun et al.: [Idiosyncrasies in Large Language Models](https://arxiv.org/html/2502.12150v2) (ICML 2025)
- Irrgang, Solopova, Zeiler, Kolossa, Nickel: [Features and Detectability of German Texts Generated with Large Language Models](https://aclanthology.org/2024.konvens-main.27.pdf) (KONVENS 2024)
- Anthropic: [Towards Understanding Sycophancy in Language Models](https://www.anthropic.com/research/towards-understanding-sycophancy-in-language-models), Paper: [arXiv 2310.13548](https://arxiv.org/html/2310.13548v4) (ICLR 2024)
- University College Cork: [New study reveals that AI cannot fully write like a human](https://www.ucc.ie/en/news/2025/new-study-reveals-that-ai-cannot-fully-write-like-a-human.html) (Dezember 2025)
- Hamilton & Mimno, EMNLP 2026: [Cornell Chronicle zu „Elias in the Lighthouse, Again?“](https://news.cornell.edu/node/333804)
- Groh et al.: [Taxonomie zur Erkennung KI-generierter Bilder](https://arxiv.org/pdf/2406.08651) (arXiv 2406.08651)
- Kellogg/Northwestern: [Are we any good at spotting AI fakes?](https://insight.kellogg.northwestern.edu/article/are-we-any-good-at-spotting-ai-fakes) und [Hullman Lab, CHI 2025](https://www.hullmanlab.northwestern.edu/paper/2025/06/01/photorealism.html)
- Keck & Stöckl: [When AI lies with charts: misleading infographics in text-to-image](https://pure.fh-ooe.at/en/publications/when-ai-lies-with-charts-misleading-infographics-in-text-to-image/) (AVI 2026)
- Universität Göttingen: [DFG-Projekt Paraphrase Types](https://www.uni-goettingen.de/de/73613.html?id=8087) (Februar 2026, ohne Ergebnisse)

### Analysen, Umfragen und Anbieterdaten

- Pangram: [9 Signs of AI Writing](https://www.pangram.com/signs-of-ai-writing), [Anzeichen für KI-Texte (DE)](https://www.pangram.com/de/signs-of-ai-writing), [Häufigste KI-Phrasen (DE)](https://www.pangram.com/de/resources/most-common-ai-phrases)
- Graphite über remio.ai: [Claude Opus 5.5 writing tells changed but did not disappear](https://www.remio.ai/post/claude-opus-5-5-writing-tells-changed-but-they-did-not-disappear)
- Gizmodo: [„This matters“: researchers identify thousands of new tells in AI writing](https://gizmodo.com/this-matters-researchers-identify-thousands-of-new-tells-in-ai-writing-2000820447)
- Mind Verse: [KI-Texte, modelltypische Phrasen](https://www.mind-verse.de/news/ki-texte-modelltypische-phrasen-erkennung-1f0d040c4728)
- All-AI.de: [ChatGPT, Claude und KI-Slop-Merkmale](https://www.all-ai.de/news/news26top/chatgpt-claude-ki-slop-merkmale)
- Originality.ai: [AI content published on LinkedIn](https://originality.ai/blog/ai-content-published-linkedin)
- t3n: [Pangram-Analyse: mehr als 40 Prozent der LinkedIn-Posts KI-generiert](https://t3n.de/news/laut-pangram-analyse-mehr-als-40-prozent-der-posts-auf-linkedin-sind-ki-generiert-1752464/)
- Adrian Krebs: [Design Slop Report](https://www.adriankrebs.ch/design-slop-report.html) und [Blog: Scoring Show HN submissions for AI design patterns](https://www.adriankrebs.ch/blog/design-slop/)
- Black Enterprise über CV Genius: [Hiring managers reject AI-generated job applications](https://www.blackenterprise.com/hiring-managers-reject-ai-generated-job-applications/amp/)
- TechIntelPro über Canva: [AI can design slides but can't fix stage fright](https://techintelpro.com/news/ai/enterprise-ai/ai-can-design-slides-but-cant-fix-stage-fright-canva-study-finds)
- Bernama über Meltwater und YouGov: [Trust in the Age of Generative AI](https://www.bernama.com/en/news.php?id=2547934)
- CX Network über Getty Images VisualGPS: [AI-generated images and customer trust](https://www.cxnetwork.com/artificial-intelligence/interviews/ai-generated-images-customer-trust-advertising)
- NIQ: [Consumer attitudes toward AI-generated ads](https://nielseniq.com/global/en/news-center/2024/niq-research-uncovers-hidden-consumer-attitudes-toward-ai-generated-ads/)
- Flitto DataLab: [Orange and teal color bias](https://datalab.flitto.com/en/company/blog/this-orange-and-teal-color-bias-shouts-that-your-image-was-ai-generated/)

### Leitfäden, Regelkataloge und Herstellerhinweise

- Wikipedia: Signs of AI writing, gelesen über [Wikiless](https://wikiless.lunar.icu/wiki/Wikipedia:AIWTW?lang=en) und [cavac.at](https://cavac.at/cavacopedia/Wikipedia%3ASigns_of_AI_writing); Zusammenfassungen: [softaworks](https://github.com/softaworks/agent-toolkit/blob/main/skills/writing-clearly-and-concisely/signs-of-ai-writing.md), [MakeUseOf](https://www.makeuseof.com/wikipedia-best-ai-writing-detection-guide/), [Blake Stockton](https://www.blakestockton.com/p/takeaways-from-wikipedias-signs-of-ai-writing-2), [HumanizeAI](https://humanizeai.com/blog/wikipedias-signs-of-ai-writing-list-plus-a-prompt-you-can-turn-into-a-skill/)
- [tropes.fyi Directory](https://tropes.fyi/directory)
- [claudisms.ai](https://claudisms.ai/)
- Here Forward: [Lose the AI accent](https://www.hereforward.ai/learn/ai-tells)
- [aismells: Emphasis Epidemic](https://aismells.pages.dev/emphasis-epidemic.html)
- Anthropic: [Prompting for frontend aesthetics](https://platform.claude.com/cookbook/coding-prompting-for-frontend-aesthetics) und [frontend-design skill](https://www.mintlify.com/anthropics/skills/reference/frontend-design)
- OpenAI: [Designing delightful frontends with GPT-5.4](https://developers.openai.com/blog/designing-delightful-frontends-with-gpt-5-4) und [Expanding on sycophancy](https://openai.com/index/expanding-on-sycophancy/)
- [Impeccable Anti-Patterns](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns)
- ux-skill: [Anti AI slop ban list](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) und [How to detect AI slop in your design](https://github.com/Laith0003/ux-skill/wiki/How-to-detect-AI-slop-in-your-design)
- [get-design-done Anti-Pattern-Katalog](https://cdn.jsdelivr.net/npm/@hegemonart/get-design-done@1.60.4/reference/anti-patterns.md)
- [Hallmark Anti-Patterns (Zusammenfassung)](https://instagit.com/Nutlope/hallmark/hallmark-anti-patterns-detected/)
- [APA Cheat Sheet: KI-Inhalte erkennen](https://apa.at/wp-content/uploads/2026/02/CheatSheet-KI-Inhalte-erkennen.pdf)
- [BSI: Deepfakes](https://bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Kuenstliche-Intelligenz/Deepfakes/deepfakes.html)
- [Mimikama: 5 Tipps zu KI-Bildern](https://www.mimikama.org/5-tipps-wie-erkenne-ich-ki-generierte-bilder)

### Text: Presse, Essays und Praxis

- t3n: [KI-Texte erkennen: Floskeln, Buzzwords, Gedankenstriche](https://t3n.de/news/ki-texte-erkennen-floskeln-buzzwords-gedankenstriche-chatgpt-1745388/), [KI-Texte erkennen: ChatGPT- und Claude-Phrasen](https://t3n.de/news/ki-texte-erkennen-chatgpt-claude-phrasen-1766310/), [Gedankenstrich, Floskeln, Struktur](https://t3n.de/news/ki-texte-erkennen-gedankenstrich-floskeln-struktur-1736947/), [Wie wir alle ein bisschen wie eine KI klingen](https://t3n.de/news/wie-wir-alle-ein-bisschen-wie-eine-ki-klingen-1693866/), [KI und Anführungszeichen](https://t3n.de/news/gemini-copilot-gpt5-ki-anfuhrungszeichen-1701473/)
- [PC-WELT: KI-Texte erkennen](https://www.pcwelt.de/?p=2547194)
- [GIGA: Floskeln in ChatGPT-Texten](https://www.giga.de/artikel/mit-diesen-floskeln-lassen-sich-chatgpt-ki-texte-erkennen/)
- [gradually.ai: KI-Text erkennen](https://www.gradually.ai/ki-text-erkennen/)
- [OMR Education: KI-Slop in Texten erkennen](https://omr.com/de/education/articles/wie-du-ki-slop-in-texten-erkennst)
- [onlinemarketing.de: LinkedIn geht gegen AI Slop vor](https://onlinemarketing.de/social-media-marketing/linkedin-geht-gegen-ai-slop-vor-typische-ki-schreibmuster)
- [HR WORKS: KI-Bewerbungsschreiben](https://www.hrworks.de/news/ki-bewerbungsschreiben/)
- [futurezone: Gedankenstriche bei ChatGPT](https://futurezone.at/amp/apps/gedankenstriche-chatgpt-weniger-nach-ki-klingen-en-em-dashes/403103160)
- [Oliver Bendel: KI und deutsche Rechtschreibung](https://www.robophilosophy.com/?p=4134)
- [Daniel Goldstein, Sprachlupe](https://www.pressenza.com/de/2024/09/sprachlupe-so-kann-chatgpt-schreiben-ohne-zu-denken/)
- [Müller & Fürstenberg, LMU: Der Sprachgebrauchsautomat](https://epub.ub.uni-muenchen.de/126944/1/Der_Sprachsgebrauchsautomat.pdf)
- [Decrypt: 5 biggest tells something was written by AI](https://decrypt.co/348923/5-biggest-tells-something-written-ai)
- [TechCrunch: OpenAI says it's fixed ChatGPT's em dash problem](https://www.techcrunch.com/2025/11/14/openai-says-its-fixed-chatgpts-em-dash-problem/)
- [Linguistically: Guilty by Punctuation](https://linguistically.substack.com/p/guilty-by-punctuation)
- [Colin Gorrie, Dead Language Society: Rhetorical analysis of AI](https://www.deadlanguagesociety.com/p/rhetorical-analysis-ai)
- [Sean Goedecke: ChatGPT house style](https://www.seangoedecke.com/chatgpt-house-style/)
- [paddo.dev: The voice drifts back](https://paddo.dev/blog/the-voice-drifts-back/)
- [LessWrong: Why do LLMs so often say „It's not an X, it's a Y“?](https://www.lesswrong.com/posts/RzPXywNbsRCss3Swy/why-do-llms-so-often-say-it-s-not-an-x-it-s-a-y)
- [Reuters Institute: How AI-generated prose diverges from human writing](https://reutersinstitute.politics.ox.ac.uk/news/how-ai-generated-prose-diverges-human-writing-and-why-it-matters)
- Hacker News: [The load-bearing vocabulary of Claude](https://news.ycombinator.com/item?id=49461817), [How to stop Claude from saying load-bearing](https://news.ycombinator.com/item?id=48905248)
- OpenAI Community: [Markdown beim Kopieren](https://community.openai.com/t/bad-chatgpt-s-markdown-in-copy-paste-working-solution/1405669), [Metadaten-Tags im Output](https://community.openai.com/t/unexpected-metadata-tags-appear-in-gpt-response-output/1264070)
- [DEJAN: AI reveal (turn0search-Marker)](https://dejan.ai/blog/ai-reveal/)
- [Topo: AI words to avoid in sales outreach](https://www.topo.io/blog/the-most-common-ai-words-to-avoid-in-sales-outreach-and-what-to-use-instead)
- [Lilach Bullock: AI-written emails getting ignored](https://www.lilachbullock.com/ai-written-emails-getting-ignored/)
- [UC Strategies: Recruiter über ChatGPT-Lebensläufe](https://ucstrategies.com/news/im-a-recruiter-and-this-one-detail-tells-me-your-resume-was-written-by-chatgpt/)
- [BuzzFeed News: Broetry auf LinkedIn](https://www.buzzfeednews.com/article/ryanmac/why-are-these-posts-taking-over-your-linkedin-feed-because) und [Boing Boing, Dezember 2017](https://boingboing.net/2017/12/07/broetry-is-the-perfect-bloggin.html)
- [Jeff Su: Your AI presentations look great but say nothing](https://www.jeffsu.org/your-ai-presentations-look-great-but-say-nothing.md)

### Design: Webseiten, UI, Folien, Diagramme

- [Alan West, DEV: Blame Tailwind's indigo-500](https://dev.to/alanwest/why-every-ai-built-website-looks-the-same-blame-tailwinds-indigo-500-3h2p)
- [prg.sh: Why your AI keeps building the same purple gradient website](https://prg.sh/ramblings/Why-Your-AI-Keeps-Building-the-Same-Purple-Gradient-Website)
- [Utsubo: Built with AI trust signals 2026](https://www.utsubo.com/blog/built-with-ai-trust-signals-2026)
- [Fountain Institute: Signs of vibe-coded UI](https://www.thefountaininstitute.com/blog/signs-vibe-coded-ui)
- [Kosta Canatselis: Spot the slop](https://world.hey.com/kostac/spot-the-slop-a-ui-designer-s-guide-to-fixing-ai-defaults-4c448c9c)
- [Capital & Compute: Fix AI slop design](https://capitalandcompute.net/blog/fix-ai-slop-design/)
- [925Studios: AI slop design tells](https://www.925studios.co/blog/ai-slop-design-tells)
- [Ask HN: How can you tell a site is vibe coded?](https://news.ycombinator.com/item?id=49290499)
- [YC-Designreview (Zusammenfassung)](https://videohighlight.com/v/DNSXlBmukck)
- [Northeast Times nach The New Yorker: AI design tools are making every website look the same](https://northeasttimes.com/2026/07/31/ai-design-tools-are-making-every-website-look-the-same/)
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

### Bilder, Logos, Video, Audio, Musik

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
- [t3n: KI-Bilder, Slop vermeiden](https://t3n.de/news/ki-bilder-social-media-anleitung-slop-vermeiden-1760151/)
- [Fast Company: Sora is fooling deepfake detectors](https://www.fastcompany.com/91428173/sora-is-even-fooling-human-deepfake-detectors)
- [imgkey: AI image tells](https://imgkey-com.pages.dev/ai-image-tells/)
- [Notebookcheck: Nano Banana Pro experiment](https://www.notebookcheck.net/Nano-Banana-Pro-experiment-How-to-recognize-AI-with-the-naked-eye.1203358.0.html)
- [PetaPixel: Three ways to spot a fake AI photo](https://petapixel.com/2025/07/23/three-ways-to-spot-a-fake-ai-generated-photo/)
- [Renderforest: Will my AI logo be unique?](https://www.renderforest.com/blog/will-my-ai-logo-be-unique)
- [A.V. Club: How to identify AI videos](https://www.avclub.com/great-job-internet-learn-how-to-identify-ai-videos)
- [Mashable über Yahoo: 9 ways to spot AI-generated video](https://tech.yahoo.com/ai/articles/9-ways-spot-ai-generated-091000786.html)
- [Africa Check über The Citizen: Veo 3](https://www.citizen.co.za/network-news/lnn/article/guide-how-to-tell-if-a-video-was-made-with-googles-new-state-of-the-art-veo-3/)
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
- [heise: Babbel-Podcast](https://heise.de/-9971881)
- [TechCrunch: NotebookLM hosts](https://techcrunch.com/2025/01/14/googles-notebooklm-had-to-teach-its-ai-podcast-hosts-not-to-act-annoyed-at-humans)
- [AP über NBC Los Angeles: AI-generated songs](https://www.nbclosangeles.com/news/national-international/ai-generated-song-things-to-check/3757782/)
- [r/SunoAI: Overly used phrases](https://axebps-redlib.hf.space/r/SunoAI/comments/1dhh61w/list_of_overly_used_phrases_in_the_generated)
- [Jack Righteous: Shimmer and hiss in Suno](https://jackrighteous.com/blogs/guides-using-suno-ai-music-creation/reduce-ai-music-noise-fix-shimmer-hiss-in-suno-ai)
- [SunoWatermark: How to tell if music is AI-generated](https://sunowatermark.com/blog/how-to-tell-if-music-is-ai-generated/)
