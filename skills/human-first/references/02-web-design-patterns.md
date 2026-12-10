# Anti-AI Patterns — konkrete No-Gos für KI-generiertes Webdesign

> **Dateityp:** Referenzmodul für `human-web-design` / Codex  
> **Version:** 0.1 · **Stand:** 14.11.2026 · **Sprache:** Deutsch (Copy-Checks DE + EN)  
> **Bereiche:** Typografie, Icon-Motive, Texte, Hero, Informationsarchitektur, Komponenten, Farbe, Bildsprache, Bewegung, Responsive, Vertrauenssignale und visuelle Gesamtwirkung.

## 0. Auftrag: nicht den nächsten generischen Look erzeugen

**Ziel:** Websites dürfen weder die auffälligen Standardmuster von KI-Website-Buildern noch deren mittlerweile typische „Anti-KI“-Gegenästhetik unkritisch reproduzieren. Entscheidungen müssen erkennbar aus **Produkt, Marke, Zielgruppe, echten Inhalten und Nutzungskontext** stammen.

**Unterscheide immer zwei Fragen:**

1. **Ist dieses Element ein wiederkehrender KI-Default?** → gegen den Katalog prüfen.
2. **Hat es hier eine echte, nachprüfbare Funktion oder Markenbegründung?** → gegebenenfalls behalten.

Ein einzelnes `Inter`, `Lucide`, eine Card, ein violetter Button oder eine zentrierte Hero-Headline ist **kein Beweis** für KI-Design. **Kombinationen, Frequenz, Gleichförmigkeit und inhaltsferne Entscheidungen** sind die stärkeren Signale. Ersetze eine als generisch erkannte Variante **nicht automatisch** durch den umgekehrten Trend (z. B. Violett → Beige; Inter → Fraunces; Cards → Bento). Leite die Alternative neu aus dem konkreten Projekt ab.

### Prioritäten (höchste zuerst)

1. Explizite Anforderungen, bestehendes Branding und vorhandene Designsysteme.
2. Inhaltliche Wahrhaftigkeit, funktionale UX, Accessibility und Lesbarkeit.
3. Produktspezifische, konsistente Gestaltung.
4. Vermeidung der unten gelisteten KI-Muster.
5. Persönliche Geschmacksurteile und Modetrends.

**Anwendungsbereich:** Neue Website oder Redesign. Auf bestehenden Sites bestehende, begründete Entscheidungen nicht wahllos auswechseln. In `design-direction.md` dokumentieren, wenn eine auffällige Entscheidung bewusst übernommen wird. Der Hybrid-Modus des Hauptskills bleibt **standardmäßig autonom**; drei Designrichtungen werden **nur auf Wunsch** angeboten.

### Stärke der Regeln

- **BLOCK** — Nicht produzieren/veröffentlichen. Entweder sachlich irreführend, inhaltslos oder ein unbegründeter, besonders auffälliger Standard-Cluster. Begründete Ausnahmen nur, wo ausdrücklich genannt.
- **REWORK** — Nicht als KI-Default übernehmen; wenn bereits vorhanden, Überarbeitung oder konkrete projektspezifische Rechtfertigung erforderlich.
- **WARN** — Auffälliges Einzelmerkmal; erst zusammen mit weiteren Signalen relevant. Kein Verbot für sich.
- **KEEP** — Zulässig und gegebenenfalls UX-notwendig. Nicht gegen die Konvention anarbeiten, nur um anders zu sein.

### Evidenzqualität

- **A — in einer veröffentlichten Stichprobe gezählt:** Messung von [plagio.dev](https://plagio.dev/blog/ai-design-tells-measured) mit 122 AI-Builder- und 125 Vergleichs-Websites (November 2026). **Explorative Convenience-Stichprobe**, keine repräsentative oder peer-reviewte Kausalstudie. Prozentwerte sind nur deskriptiv.
- **B — wiederkehrende dokumentierte Designer-/Community-Beobachtung:** u. a. [The New Yorker, Juni 2026](https://www.newyorker.com/culture/infinite-scroll/the-ai-design-aesthetic-thats-taking-over-the-internet), [Anthropic, Frontend Design](https://claude.com/resources/articles/improving-frontend-design-through-skills), [slop-detect](https://www.slop-detect.com/docs). Wertvolle Heuristik, **kein** Herkunftsnachweis.
- **C — Designheuristik / subjektives Warnsignal:** Nur in Verbindung mit anderen Merkmalen bewerten.

---

## 1. Globale harte No-Gos (immer prüfen)

| ID | Nicht machen | Stattdessen machen | Status |
|---|---|---|---|
| G01 | Testimonials, Personen, Avatar-Fotos, Sternebewertungen oder Zitate erfinden | Nur belegte Testimonials mit Freigabe/Quelle; sonst Abschnitt weglassen | **BLOCK** |
| G02 | Kundenzahlen, „10k+ users“, „99.9% uptime“, Umsatz, Zeitersparnis, Awards oder Zertifikate erfinden | Belegte Zahl mit Kontext, Messzeitraum und Herkunft; sonst keine Zahl | **BLOCK** |
| G03 | Kunden- oder Partnerlogos ohne tatsächliche Beziehung einsetzen | Nur reale, zulässige Logos nutzen; sonst konkrete Referenzen oder Anwendungsbeispiele ohne Logos | **BLOCK** |
| G04 | „Live“, „Online“, „New“, „Beta“, „Popular“, „Trending“, „Trusted“ als dekorative Badges ohne belastbaren Zustand nutzen | Badge nur bei wirklichem Status samt sinnvoller Bedeutung | **BLOCK** |
| G05 | Produkt-Screenshots, gefälschte Dashboards, Terminalausgaben oder Performance-Kurven als reale Funktion ausgeben | Echte UI/Daten oder **klar gekennzeichnete** Konzeptegrafik verwenden | **BLOCK** |
| G06 | Eine H1 schreiben, die auf Buchhaltung, Fitness und Marketing gleichermaßen passt | Zielgruppe, konkretes Problem und/oder tatsächlich einzigartigen Mechanismus benennen | **BLOCK** |
| G07 | Standardmäßig „Hero → 3 Featurecards → Zahlen → Testimonials → FAQ → Final CTA“ erzeugen, ohne die Inhalte zu prüfen | Abschnittsfolge aus Nutzerfragen, Produktbeweisen und Aufgaben ableiten | **REWORK** |
| G08 | Alle Unterseiten ungeachtet ihres Zwecks mit derselben Card-/Eyebrow-/Headline-Grammatik füllen | Je Seitentyp eine geeignete Inhaltsstruktur; systematisch zusammenhängende Typo/Navigation bewahren | **REWORK** |
| G09 | UI-Elemente nur ergänzen, um „professionell“, „modern“, „AI-powered“ oder „premium“ auszusehen | Jedes auffällige Element braucht eine Informations-, Navigations- oder Markenfunktion | **REWORK** |
| G10 | Die Anti-AI-Gegenuniform „Beige + Rust + Display-Serif + kursives Wort + Mono-Eyebrow“ zum neuen Standard machen | Stil unabhängig davon aus echter Marke/Content bestimmen | **REWORK** |

---

## 2. Schriftarten und Typografie

**Konkrete Beobachtung:** In der 247-Sites-Stichprobe wurde `Inter/Systemfont` bei **51 % KI vs. 30 % Vergleich** gefunden; die Gruppe `Space Grotesk / Geist / Instrument Serif / Syne / Fraunces` bei **8 % vs. 2 %**. Das ist ein Warnsignal für unkritische Defaults, **keine Font-Blacklist**. [Quelle](https://plagio.dev/blog/ai-design-tells-measured)

### 2.1 Watchlist konkreter Fontfamilien (WARN, nicht automatisch ersetzen)

- **Generische UI-Defaults:** `Inter`, `Roboto`, `Arial`, `system-ui`, `SF Pro` (wo passend), `Helvetica`.
- **Aktuelle Toolchain-/„designerly“-Defaults:** `Geist`, `Space Grotesk`, `Instrument Serif`, `Syne`, `Fraunces`, `Outfit`, `Sora`.
- **Wiederkehrende Editorial-Ersatzfonts:** `Playfair Display`, `Lora`.
- **Dekorativer Tech-Default:** `JetBrains Mono`.

**Regel:** Wird eine dieser Familien bei einem **neuen** Markenprojekt gewählt, muss der Entwurf stillschweigend intern beantworten: „Warum gerade dieser Font für genau dieses Produkt?“ Kein Font-Wechsel allein wegen des Namens. Font-Verfügbarkeit, Glyphen, Ladeperformance, Lesbarkeit, korrekte Lizenz und passende Schnitte beachten.

| ID | Erkennbares Muster | Nicht machen | Stattdessen / Prüffrage | Status / Evidenz |
|---|---|---|---|---|
| T01 | Ganze Site in Inter/Geist/System ohne Typokonzept | Default blind aus dem Scaffold übernehmen | Rollen von Display-, Lese-, UI- und Zahlentypografie projektbezogen festlegen | WARN · B |
| T02 | `Space Grotesk` automatisch als „nicht Inter“ | Gegen-Default verwenden | Erst andere konkrete Typorichtungen prüfen, auch begründete Inter-Nutzung erlauben | REWORK · B |
| T03 | `Instrument Serif` + neutrale Sans als Instant-Luxus | Serifpaarung ohne Markenkontext einsetzen | Serif nur wenn inhaltlicher/editorialer Charakter wirklich trägt | WARN · B |
| T04 | Fraunces/Syne/Outfit/Sora automatisch als „unique“ | Populären nächsten Generator-Font austauschen | Schrifteignung anhand Charakter und tatsächlicher Content-Beispiele beurteilen | WARN · B/C |
| T05 | Monospaced Label über fast jeder Überschrift | Technik-Ästhetik durch unnötige Mono-Eyebrows simulieren | Kategorie nur anzeigen, wenn sie zusätzliche Information trägt | REWORK · A/B |
| T06 | Kleine GROSSBUCHSTABEN mit starkem Tracking über jeder Section | Jede H2 mit redundanter Mini-Zeile beginnen | Überflüssige Labels streichen, Abschnittshierarchie über Inhalt/Typo bauen | REWORK · A |
| T07 | Einzelnes kursives Serif-Wort in großer Sans-H1 | Deko-Accent-Word als universelle Geschmacksformel | Betonung aus Aussage und Markenstimme ableiten, nicht als Signatur der KI | WARN · B |
| T08 | Ganze abstrakte Phrase 72–96 px mit `letter-spacing:-.06em` | Displaywirkung allein über riesige Schrift und enges Tracking herstellen | H1-Inhalt kürzen/präzisieren; Größe an Zeilenlänge, Font und Viewport koppeln | WARN · B |
| T09 | Drei expressive Fontfamilien ohne unterschiedliche Rollen | Stil-Stack statt System | Pro Font klare Rolle, Gewichte und Prioritäten definieren | REWORK · C |
| T10 | `JetBrains Mono` für jede Zahl und jeden Tag, weil „AI / Dev“ | Monospace als beliebige Dekoration | Mono für Code, Tabellenzahlen oder begründete Markenidentität | WARN · B |
| T11 | Überall gleiche Überschriftengröße und Zeilenlänge | Sections wie generierte Slides setzen | Typohierarchie aus Inhalt und Textdichte ableiten | REWORK · C |
| T12 | Desktop-Typografie nur linear auf Mobile verkleinern | Gleiche Zeilenlängen und Umbrüche erzwingen | Mobile H1, Zeilenlängen und Bildfolge neu komponieren | REWORK · C |

**Messhinweis A:** Kleine Versal-Labels über Abschnittstiteln traten in der Stichprobe bei **25 % KI / 5 % Vergleich** auf. [Quelle](https://plagio.dev/blog/ai-design-tells-measured)

---

## 3. Icon-Motive und Icon-Behandlung

**Nicht die Icon-Library verbieten:** Lucide, Heroicons, Phosphor, Tabler und Radix sind normale, brauchbare Bibliotheken. In der Stichprobe war Lucide zwar häufiger bei KI-Builder-Seiten, der Autor **nahm Library-Fingerabdrücke aber bewusst nicht in den visuellen Score auf**. [Quelle](https://plagio.dev/blog/ai-design-tells-measured)

### 3.1 Konkrete Icon-Motiv-Warnliste (Namen je nach Library unterschiedlich)

`Sparkles`, `Sparkle`, `Stars`, `Wand`, `WandSparkles`, `MagicWand`, `Bot`, `Brain`, `BrainCircuit`, `Rocket`, `Zap`, `Bolt`, `Globe`, `Shield`, `ShieldCheck`, `Gauge`, `Workflow`, `CircleCheck`, `MessageCircle`, `ArrowUpRight`, `TrendingUp`.

**Diese Motive sind nicht pauschal verboten.** Kritisch ist ihre Verwendung als **Bedeutungsersatz**: Sparkles steht automatisch für „AI“, Rocket für „Launch“, Shield für „Secure“, Globe für „Global“, Zap für „Fast“, ohne reale Aussage.

| ID | Nicht machen | Stattdessen machen | Status / Evidenz |
|---|---|---|---|
| I01 | ✨/`Sparkles` automatisch neben jede AI-Funktion setzen | Wenn ein Icon nötig ist, spezifischen Arbeitsvorgang abbilden; sonst weglassen | REWORK · B |
| I02 | `Brain`, `Bot`, `Rocket`, `Zap`, `ShieldCheck` für generische Featuretexte einsetzen | Konkretes Objekt oder Handlung visualisieren; nicht per Metapher Behauptung simulieren | REWORK · B |
| I03 | Jedes Feature-Icon in identischer 40–48-px-farbiger Rounded-Square-Kachel | Icon direkt am Label, in funktionalem Kontext oder kein Icon | REWORK · A/B |
| I04 | Jeder Icon-Kachel andere Pastellfarbe zuordnen | Farben nur bei wirklicher Kategorie-/Statusbedeutung differenzieren | WARN · B |
| I05 | Jede Card/Icon-Zeile mit `ArrowUpRight` dekorieren | Pfeil nur bei tatsächlich navigierbarer oder gerichteter Interaktion | WARN · B |
| I06 | sechs nahezu identische Icons mit gleicher visueller Gewichtung | Inhalte priorisieren und ggf. als echte Produktansicht, Liste oder Vergleich zeigen | REWORK · A/B |
| I07 | Emoji ⚡🚀✨🤖 als Standard-UI-Symbolik einer professionellen Marke | Einheitliche Icon-Sprache oder echte Inhalte nutzen; Emoji nur bei bewusst lockerer Brand Voice | WARN · B |
| I08 | Mix aus Outline-, Filled-, Duotone- und Emoji-Symbolik ohne System | Eine konsistente Icon-Grammatik mit semantisch begründeten Ausnahmen | REWORK · C |

**Messhinweis A:** Icon in getöntem Quadrat über jeder Feature-Überschrift: **11 % KI / 1 % Vergleich** in der 247-Sites-Stichprobe. [Quelle](https://plagio.dev/blog/ai-design-tells-measured)

**Entscheidungstest:** Wenn Entfernen des Icons weder Verständnis noch Navigation verschlechtert, Icon entfernen. Bei echten Tool-/Dateitypen, Bedienaktionen, Status oder Barrierefreiheit kann es sinnvoll sein.

---

## 4. Texte, H1, Section-Überschriften, CTAs und Mikrocopy

### 4.1 Englische Warnliste — wortwörtliche Formeln

`Unlock your potential` · `Unlock the power of …` · `Elevate your …` · `Supercharge your workflow` · `Transform the way you …` · `Reimagine …` · `Revolutionize your …` · `The future of X is here` · `Your all-in-one platform for …` · `Everything you need to …` · `Built for teams that …` · `Designed to help you …` · `Work smarter, not harder` · `Seamless from start to finish` · `Effortless …` · `Powerful. Simple. Fast.` · `Not just X. A better way to Y.` · `More than X — it’s Y.` · `X, reimagined.` · `Built different.` · `Where X meets Y.` · `Say goodbye to X.` · `Ready to transform your X?` · `Start your journey today.`

### 4.2 Deutsche Warnliste — sinngleiche Formeln

`Entfalte dein volles Potenzial` · `Nutze die Kraft von …` · `Bringe X auf das nächste Level` · `Revolutioniere dein Business` · `Transformiere die Art, wie du …` · `Die Zukunft von X beginnt jetzt` · `Alles, was du für X brauchst` · `Die All-in-One-Lösung für …` · `Einfach. Schnell. Sicher.` · `Mühelos zu …` · `Nahtlos integriert` · `Mehr als nur X` · `Nicht einfach X, sondern Y` · `X neu gedacht` · `Bereit für den nächsten Schritt?` · `Starte noch heute` · `Jetzt durchstarten` · `Alles aus einer Hand` · `Ganzheitliche Lösungen` · `Intelligent. Effizient. Innovativ.`

### 4.3 Generische CTAs (kontextabhängige Warnsignale)

`Get Started`, `Learn More`, `Try for Free`, `See It in Action`, `Explore`, `Discover More`, `Mehr erfahren`, `Jetzt starten`, `Kostenlos starten`, `Entdecken`, `Loslegen`.

**Wichtig:** Diese Wörter kommen auch auf handgestalteten Sites vor. Die Stichprobe fand Sammel-Buzzwords wie `unlock`, `seamless`, `supercharge` bei **9 % KI und 9 % Vergleich**. Eine **Einzelwort-Blacklist ist fachlich unhaltbar**. Alarm bei austauschbaren Formeln **plus** fehlender Produktspezifik. [Quelle](https://plagio.dev/blog/ai-design-tells-measured)

| ID | Nicht machen | Stattdessen machen | Status / Evidenz |
|---|---|---|---|
| C01 | „X, reimagined.“ als H1 ohne Erklärung | Benennen, was anders ist, für wen und wodurch | REWORK · B |
| C02 | „Not X. Y.“ / „Nicht X, sondern Y“ reflexhaft | Einen präzisen Fakt oder Nutzen statt künstlicher Antithese nennen | WARN · B |
| C03 | „Fast. Secure. Effortless.“ / „Einfach. Schnell. Sicher.“ als Standard | Überprüfbare Produktmerkmale oder Nutzungsaufgaben priorisieren | WARN · B |
| C04 | „Unlock / Elevate / Transform“ ohne direktes Objekt/Mechanismus | Konkrete Handlung, Ergebnis und Einschränkung benennen | REWORK · B |
| C05 | H1 und Subline wiederholen denselben Claim in anderen Worten | Subline liefert Ergänzung: Funktionsweise, Zielgruppe, Nachweis oder Einschränkung | REWORK · C |
| C06 | Jeder Section eine H2 mit „The future of …“ oder „Why choose us“ geben | Leserfrage, echtes Feature oder Use Case als Überschrift verwenden | REWORK · B |
| C07 | **Alle** CTAs „Get Started“ oder „Mehr erfahren“ nennen | Klickziel benennen: „Demo ansehen“, „Preise prüfen“, „Beispielangebot öffnen“ | WARN · C |
| C08 | Erfundenes Kundenvokabular, nicht belegte Erfolgsversprechen | Produkteigenschaften aus Briefing, Code, Docs oder belegten Daten übernehmen | BLOCK |
| C09 | Zehn Buzzwords in kurzer Hero-/Feature-Copy | Unnötige Verstärker kürzen, Verben und Substantive konkretisieren | REWORK · B |
| C10 | Überall symmetrische Dreiwort-Claims | Nur reale Dreiergruppen verwenden; unterschiedliche Textlängen zulassen | WARN · B |
| C11 | Kundenstimmen als generische Stockperson mit Initial „Sarah M.“ | Verifizierte Person oder keine Testimonials | BLOCK |
| C12 | Ein künstlicher „Friendly AI“-Tonfall mit gleicher Satzmelodie auf jeder Seite | Tonalität nach bestehenden Markentexten, Zielgruppe und Fachsprache | REWORK · C |
| C13 | Übermäßige Gedankenstriche und aufgesetzte Gegensätze als Werbestil | Natürliche Satzstruktur und projektbezogene Sprache | WARN · B/C |
| C14 | „Frequently Asked Questions“ standardmäßig am Ende, obwohl keine echten Fragen existieren | FAQ nur bei bekannten Einwänden, Supportfragen oder Suchintentionen | REWORK · C |

### Copy-Portability-Test (hart)

> Kann die H1 zusammen mit ihrer Subline praktisch unverändert auf eine Buchhaltungssoftware, ein Fitnessprodukt und eine Agenturseite übertragen werden?

**Wenn ja:** neu schreiben, **bevor** das Layout festgelegt wird. Keine Produkteigenschaften erfinden, um konkreter zu klingen. Bei unzureichendem Briefing eher sachlich formulieren als etwas behaupten.

---

## 5. Hero, Seitenarchitektur und Navigation

| ID | Erkennungssignal / Nicht machen | Stattdessen machen | Status / Evidenz |
|---|---|---|---|
| H01 | Hero: dünne „New/Beta“-Pill → zentrierte XXL-H1 → vage Subline → zwei CTAs → Mockup | Hero anhand Hauptaufgabe, Beweisführung und realer Produktansicht komponieren | REWORK · A/B |
| H02 | „Announcing …“ / „Available now“ als hübsche, aber inhaltslose Hero-Pill | Nur echte Ankündigung mit relevantem Datum/Link/Status | BLOCK, wenn unwahr; sonst WARN |
| H03 | Ein Highlight-Wort im H1-Gradient zur Standard-Signatur machen | Betonung durch Inhalt, semantische Gewichtung oder projektspezifische Typografie | WARN · B |
| H04 | Zwei gleich laute CTAs standardmäßig in jedem Hero | Klare primäre Aufgabe; sekundäre Aktion nur bei eigenständiger Nutzerintention | WARN · B |
| H05 | Unter jeden Hero einen frei erfundenen Browser-/Dashboard-Mockup setzen | Echte Produktfunktion, Arbeitsergebnis, Objekt oder Prozess zeigen | BLOCK, wenn als echt ausgegeben; sonst REWORK |
| H06 | Gleicher Hero auf jeder neu erzeugten Website | Marke, Publikum und Produktmechanik müssen die Komposition erkennbar verändern | REWORK · B |
| H07 | Immer Header mit Logo links, 4 Navlinks mittig, rechter Pill-CTA als unveränderlicher Default | Navigation aus Seitenumfang und Nutzerwegen entwickeln; vertraute Muster bewusst beibehalten | WARN · C |
| H08 | Selbe Section-Reihenfolge für jedes Produkt (Features → Social Proof → Pricing → FAQ) | Entscheidungen nach Informationsbedarf, Kaufprozess, Conversion- und Vertrauensfragen | REWORK · B |
| H09 | Alle Sections exakt gleiche 2-Spalten-Struktur und alternierende Links/Rechts-Grafik | Abfolge aus tatsächlicher Content-Hierarchie; Rhythmus nicht mechanisch wiederholen | REWORK · B |
| H10 | Footer mit 5 Spalten Fantasie-Links oder inhaltlosen Claims füllen | Nur vorhandene Ziele, rechtlich nötige Links und nützliche Navigation | REWORK · C |

**Messhinweis A:** Hero-Pill **17 % KI / 4 % Vergleich**. [Quelle](https://plagio.dev/blog/ai-design-tells-measured)

---

## 6. Komponenten, Feature-Grids, Bento, Cards, Tabellen und Social Proof

| ID | Nicht machen | Stattdessen machen | Status / Evidenz |
|---|---|---|---|
| U01 | Standardmäßig genau **3 oder 6 gleichartige Feature-Cards** produzieren | Anzahl aus realen Features; Informationsarchitektur und Darstellungsform passend zum Inhalt | REWORK · A |
| U02 | Jede Card erhält Icon-Kachel → H3 → zwei Zeilen Copy → Pfeil | Wiederholte Dekoration abbauen; echte Produkt-/Inhaltsunterschiede zeigen | REWORK · A/B |
| U03 | **Bento-Wall** als Ersatz für fehlende Informationshierarchie | Ungleiche Flächen nur, wenn auch Bedeutung und Contentdichte ungleich sind | REWORK · B |
| U04 | Cards innerhalb von Cards innerhalb von Cards | Hierarchie möglichst mit Typo, Raum, Gruppen und Trennern aufbauen | REWORK · B |
| U05 | Jede Card bekommt gleichen Schatten, Radius, Hover-Lift und Mindesthöhe | Komponentenrollen definieren; Höhen dürfen nach Inhalt variieren | WARN · B |
| U06 | Jede Card bekommt zufällige Pastellfarbe | Kategorienfarben nur mit echter Semantik; sonst ruhige Systemfarben | WARN · B |
| U07 | Schritte **01/02/03** für drei **nicht sequenzielle** Vorteile | Nummern nur für Ablauf, Reihenfolge oder Priorität; sonst echte Kategorien | REWORK · A/B |
| U08 | Standard-Stat-Leiste „10k+ / 99.9% / 24/7“ ohne Beleg | Verifizierte Metriken mit Zeitraum und Quelle; sonst weglassen | BLOCK |
| U09 | Fake-Logo-Wall oder endloses Logo-Marquee | Reale Kunden-/Partnerlogos mit Berechtigung; echte Cases besser als Scheinbeweise | BLOCK, wenn erfunden |
| U10 | „As Seen In“ ohne echte Pressequelle | Nur nachweisbare Erwähnungen mit Links | BLOCK |
| U11 | Testimonial-Karten mit fünf Sternen, Avatar-Initialen und erfundenen Rollen | Verifizierte Stimmen oder sachliche Produktbeweise | BLOCK |
| U12 | Alle FAQ-Fragen/Antworten aus Standard-SaaS-Schablone | Nur echte Kauf-, Support- oder Funktionsfragen aufnehmen | REWORK · C |
| U13 | Pricing mit künstlichem „Most Popular“/Glow, wenn kein realer Favorit begründet ist | Preise, Unterschiede und Tarifbedingungen transparent; Empfehlung nur mit Grund | BLOCK bei irreführender Darstellung |
| U14 | Dashboards aus dekorativen KPIs und Platzhalter-Charts bauen | Echte Aufgaben und Zustände, nachvollziehbare Daten, sinnvolle Leerdarstellungen | BLOCK, wenn Fake als produktiv ausgegeben |
| U15 | Jeder Bereich als gleiche optisch isolierte Box | Struktur auch durch räumliche Nähe, Linien, Typo und klare Gruppierung | REWORK · B |
| U16 | Tabs, Accordions oder Sidebars nur einsetzen, weil die Library sie anbietet | Interaktionsmuster nach Menge, Nutzerfrage und Bedienaufgabe | WARN · C |
| U17 | Ribbons, Status-Pills und Labels zu jeder Featurezeile addieren | Status nur bei echtem Zustand; andernfalls streichen | REWORK · B |

**Messhinweis A:** 3/6 identische Cards **30 % KI / 11 % Vergleich**; nummerierte Schritte **20 % / 7 %**; Default-Tailwind-Schatten **27 % / 5 %**. [Quelle](https://plagio.dev/blog/ai-design-tells-measured)

---

## 7. Farben, Gradients, Glows, Shapes und Materialwirkung

**Nicht verbieten:** Violett, Beige, Orange, Dark Mode, Border-Radius, Gradients, Schatten oder Glassmorphism an sich. **Verbieten:** ihre unreflektierte Zusammenstellung zu wiedererkennbaren Paketen.

| ID | Erkennbares Muster / Nicht machen | Stattdessen machen | Status / Evidenz |
|---|---|---|---|
| V01 | **Purple/Indigo Gradient + Gradient-Headline + Glow-Blob + Glass-Cards** als universeller AI-/Tech-Look | Projektbezogene Farb- und Materiallogik; abweichende Komposition statt Farbtausch | REWORK · B |
| V02 | Violett/Indigo `#6366f1`, `#8b5cf6` blind aus Tailwind übernehmen | Bestehende Markentokens oder bewusst entwickelte Palette verwenden | WARN · B |
| V03 | **Creme/Beige + Rost/Terrakotta + Serif + Italic-H1 + Mono-Eyebrows** als automatische „human“-Antwort | Nicht über Stilklischee gehen; Identität aus Marke/Medium/Content ableiten | REWORK · B |
| V04 | Glühende Aurora-/Mesh-Gradient-Blobs über große Flächen als Inhalt ersetzen | Visuelle Elemente nur mit konkreter Identität, Informationsfunktion oder echter Art Direction | REWORK · B |
| V05 | Glassmorphism auf fast allen Panels | Glas nur bei nachvollziehbarer Ebenenbeziehung und lesbarem Kontrast | REWORK · B |
| V06 | Farbiger Randschimmer oder Border-Stripe an jeder Card | Bedeutung/Semantik statt beliebiger Farbakzente | WARN · B |
| V07 | `rounded-2xl`/`rounded-3xl` auf jedem Container und `rounded-full` auf jedem Button | Radius aus Komponentenrollen und Markencharakter ableiten | WARN · B |
| V08 | Schatten überall statt echter Informationshierarchie | Flache Flächen/Divider/Spacing dort, wo keine Elevation existiert | WARN · B |
| V09 | Jede Karte/Section in anderem Pastellton, obwohl Kategorien gleichwertig | Farben durch Status, Bedeutung oder ausgewählte Marke begründen | REWORK · B |
| V10 | Dunkle Site + schwaches Grau für fast allen Body-Text | Kontrast, Leseaufgabe und visuelle Gewichtung wirklich prüfen | REWORK · C |
| V11 | CSS-Farbwerte aus einem Standard-Kit ohne Brand- oder Nutzungsgrund | Tokens gezielt dokumentieren (`background`, `surface`, `text`, `accent`, `state`) | WARN · C |
| V12 | Maximaler Effekt-Stack: Noise + Glows + Blur + Glass + Shadows + Gradient in einer Hero | Einen bewusst priorisierten visuellen Mechanismus statt Effektakkumulation | REWORK · C |

**Wichtiger Gegenbefund:** Große violette/indigofarbene Flächen waren in der Stichprobe **2 % KI / 6 % Vergleich**; Buzzwords und Purple-Buttons waren keine aussagekräftigen Einzelmarker. [Quelle](https://plagio.dev/blog/ai-design-tells-measured)

---

## 8. Bildsprache, Illustrationen, Mockups und „Fake-Tech“

| ID | Nicht machen | Stattdessen machen | Status / Evidenz |
|---|---|---|---|
| B01 | Abstrakte 3D-Glaskugel/Blob als austauschbares Hero-Bild | Reales Produkt, Material, Prozess, Menschen, Ort oder eigene Illustration | REWORK · B/C |
| B02 | Generisches KI-Teamfoto als Bild des echten Teams ausgeben | Nur echte Menschen zeigen oder KI-Visualisierung explizit kennzeichnen | BLOCK bei Täuschung |
| B03 | Surreale AI-Hände, Roboterköpfe oder „leuchtendes Gehirn“ als Standardvisual | Produktkontext, Funktion und tatsächliche Nutzerumgebung abbilden | REWORK · B/C |
| B04 | Fiktive macOS-Fensterleisten/Terminale allein als Tech-Dekoration | Reale Produktansicht/Codebeispiel mit echter Funktion oder die Fensterattrappe weglassen | REWORK · B |
| B05 | Stockartige Bild-Mischung ohne wiederkehrende Perspektive/Licht/Farbwelt | Einheitliche, auf Brand und Inhalt abgestimmte Bildredaktion | WARN · C |
| B06 | Diagramme/Mockups mit sinnlosen Zahlen, Tabellenzeilen und Dummy-Text zur „Füllung“ | Reale oder deutlich als Demo gekennzeichnete Daten mit verständlichen Achsen/Labels | REWORK; BLOCK bei vorgetäuschter Wahrheit |
| B07 | Jede Illustration aus derselben unmotivierten Lottie/3D-Bibliothek | Wenn Illustration, dann eigens definierte Formen, Material, Perspektive und Inhalt | WARN · C |
| B08 | Vollständig auf Dekorationsbilder setzen, obwohl echte Fotos/Screenshots verfügbar sind | Verfügbare Originalbilder und realen Produktworkflow priorisieren | REWORK · A/B |

**Messhinweis A:** Fotos/Video auf mindestens etwa 15 % der Seitenfläche: **38 % KI / 60 % Vergleich**; große individuelle Illustrationen: **5 % / 12 %**. Das ist **keine** Vorschrift, Fotos auf jede Seite zu setzen. [Quelle](https://plagio.dev/blog/ai-design-tells-measured)

---

## 9. Animationen, Hover und Mikrointeraktionen

| ID | Nicht machen | Stattdessen machen | Status / Evidenz |
|---|---|---|---|
| M01 | Gleicher Fade-up/Revealscroll auf fast **allen** Sections | Animation nur für funktionale Orientierung oder wenige bewusst gestaltete Momente | REWORK · B |
| M02 | Jede Card hebt sich mit `translateY(-4px)` und stärkerem Schatten | Hover kommuniziert wirkliche Klickbarkeit/Zustandsänderung; nicht rein mechanisch | REWORK · B |
| M03 | Überall Stagger-Effekte mit identischer Verzögerung | Animationen nach Informationspriorität und Nutzerfluss einsetzen | WARN · B |
| M04 | Cursor-following Spotlight als Universal-Hero-Feature | Nur bei bewusst interaktivem Konzept und gutem Performance-/Accessibility-Verhalten | WARN · B |
| M05 | Pulsierender grüner Punkt „Live“ ohne echten Livezustand | Statischer, wahrer Status oder gar kein Punkt | BLOCK |
| M06 | Endloser Ticker/Marquee für statische Marketingbegriffe | Statische Darstellung; Bewegung nur bei tickerartiger realer Information oder begründeter Marke | REWORK · B |
| M07 | Jeder Button mit Glow/Ripple/Bounce und Icon-Move | Ein kohärentes, kontrolliertes Interaktionssystem | WARN · C |
| M08 | `prefers-reduced-motion` ignorieren | Animationsreduktion respektieren; Funktion ohne Motion erhalten | BLOCK (Accessibility) |

---

## 10. Mobile, Responsive und funktionale UX

Diese Regeln sind **Qualitätsanforderungen**, keine Behauptungen, sie bewiesen KI-Herkunft.

| ID | Nicht machen | Stattdessen machen | Status |
|---|---|---|---|
| R01 | Desktop ausschließlich `grid-cols-3` → `grid-cols-1` herunterstapeln | Informationshierarchie, Bildzuschnitt, Reihenfolge und Interaktionen auf Mobile prüfen | REWORK |
| R02 | Alle Hero-Deko (Pills, Glows, Browserrahmen, redundante CTAs) auf 320–360 px unverändert lassen | Auf kleinen Screens inhaltlich priorisieren; dekorative Last reduzieren | REWORK |
| R03 | Desktop-Screenshot so stark verkleinern, dass Text unlesbar wird | Ausschnitt, echte Mobile-UI oder schrittweise Ansicht | REWORK |
| R04 | Horizontales Scrollen als Folge großer Display-Headlines oder breiter Cards | Reflow ohne Informationsverlust, außer bei begründeten Datenkomponenten | BLOCK (Accessibility) |
| R05 | Hover-only Bedienung oder fehlender Tastaturfokus | Tastatur, Touch und sichtbaren Fokus berücksichtigen | BLOCK (Accessibility) |
| R06 | Konventionelle, bekannte UX-Muster verbieten, um „menschlicher“ auszusehen | Navigation, Formulare, Checkout, Tabs, Sidebars und Tabellen bei echtem Bedarf beibehalten | KEEP |
| R07 | Mobile nur im Browser-Simulator schätzen, ohne Layout zu prüfen | Mindestens 320/360, 768, 1280 und breiten Desktop visuell kontrollieren | REWORK |

Orientierung: [WCAG 2.2](https://www.w3.org/TR/WCAG22/) (u. a. Reflow, Kontrast, Fokus, Target Size). **Accessibility darf nie einer Anti-KI-Regel geopfert werden.**

---

## 11. Die besonders auffälligen Kombinations-Fingerabdrücke

Prüfe **Cluster**, nicht nur einzelne Token. Bei einer neuen Website sind folgende Bundles ohne konkrete Projektbegründung **REWORK**:

| Cluster | Merkmale, die gemeinsam auftreten | Woran man ihn erkennt | Gegenmaßnahme |
|---|---|---|---|
| **K01 · Standard-Vibecode-SaaS** | White/near-black + purple gradient + centered hero + pill + 2 CTAs + mockup + 3 cards + icons + FAQ | Modellstandard aus vielen Landingpages | Seitenfolge, Hero-Beweis und Komponenten aus echten Nutzerfragen neu entwickeln |
| **K02 · 2026 Editorial-„Human“-Preset** | Cream + terracotta/rust + große Display-Serif + ein kursives Wort + Mono-Eyebrows + Hairlines + Ticker | Das als Anti-AI vermarktete KI-Gegenklischee | Farbe/Typo/Grammatik aus realem Markencharakter statt Trend ableiten |
| **K03 · Icon-Card-Factory** | 3/6 Cards + 40–48px tinted icon square + H3 + 2-Zeilen-Copy + gleiche Hoveranimation | Module wirken austauschbar | Features neu priorisieren und passende Inhaltsform wählen |
| **K04 · Fabricated Trust** | 10k+ Nutzer + 99.9% uptime + fiktive Kundenlogos + anonyme 5-Sterne-Zitate | Scheinbeweise ohne Quellen | Unbelegte Aussagen komplett löschen; echte Belege verwenden |
| **K05 · AI-Magic** | Sparkles + Brain/Bot/Rocket + „supercharge“ + gradient headline + glowing shapes | KI wird grafisch als Zauber statt Funktion erklärt | Tatsächliche AI-Arbeitsschritte, Ergebnisse und Grenzen zeigen |
| **K06 · Dashboard-Sludge** | Identische KPI-Karten + leere Fake-Charts + bunte Statuschips + halbtransparente Panels | Attrappe wirkt wie UI-Baukasten | Echte Primäraktionen, State-Machine und produktbezogene Datenhierarchie |
| **K07 · Scroll-Template** | dieselben Eyebrows + Split-Sections + Fade-up + Hover-Lift + Final CTA, endlos wiederholt | Inhalt wurde einem Bewegungs-/Komponentenschema untergeordnet | Sections nach Inhalt umbrechen; wiederholten Deko-Code entfernen |
| **K08 · Fake-Technical** | Pseudo-Terminal + Browser-Chrome + Monospace überall + Copy über „innovation“ | „Tech“ wird lediglich behauptet | Echte Workflows/API-Beispiele oder dokumentierte Produktansichten |

### Kombinations-Gate (eigene Skill-Heuristik, **keine** gemessene Forschungsregel)

1. **Einzelmerkmal:** Als Hinweis markieren; bei legitimer Designentscheidung kein Problem.
2. **≥ 3 Signale aus einem Cluster innerhalb eines Hero-/Section-Bereichs:** starken Warnhinweis erzeugen, Projektbegründung prüfen.
3. **≥ 4 Signale aus einem Cluster** oder **dieselbe Schablone ≥ 3-mal auf einer Seite:** Abschnitt **nicht abnehmen**, sondern neu komponieren — sofern kein bewusster, funktionaler Grund dokumentiert ist.
4. **Irreführender Content, falscher Status, erfundener Beleg:** immer BLOCK, unabhängig vom Stil.
5. **Nie** als automatische Korrektur in den anderen Cluster springen (K01 → K02 ist kein Erfolg).

Wenn ein Regelverstoß **begründet und erforderlich** ist, dokumentiere kurz: `Regel-ID → Grund → warum keine bessere Alternative`. Bestehende Brand-Vorgaben und funktionale Komponenten haben Vorrang vor Geschmacksheuristiken.

---

## 12. Durchführung des Audits für den späteren Hauptskill

**Preflight — vor der Gestaltung**

- Marke, reale Inhalte, Zielgruppe, Kernaufgabe, bestehende Assets/Design-Tokens und notwendige Vertrauensnachweise erfassen.
- Ohne Markenmaterial **keine** frei erfundenen Produktversprechen/Referenzen generieren; Annahmen klar kennzeichnen.
- Default-Cluster K01–K08 aktiv meiden; keine Gegenuniform wählen.
- Font-, Icon- und Text-Watchlists nur als Warnlisten nutzen.

**Während der Umsetzung**

- Bei jeder H1: **Copy-Portability-Test**.
- Bei jeder Icon-Card: **Icon-Notwendigkeit und Inhaltsform** prüfen.
- Bei jedem Badge, jeder Zahl, jedem Logo: **Nachweis/realer Status**.
- Bei jeder zusätzlichen Section: **Bringt sie neue Information?**
- Bei Font-, Palette- und Komponentenwahl: **Warum passt das speziell zu diesem Produkt?**

**Render-Audit — nach der Umsetzung, verbindlich**

- Vollständige Screenshots (nicht nur Code) für Desktop und Mobile prüfen.
- Seite neben 2–3 Designs aus anderen, früheren Projekten vergleichen. Wiederholt sich dieselbe Hero-Geometrie, Fontpaarung, Palette oder Cardform, obwohl die Marken verschieden sind? → neu entwerfen.
- CSS-/DOM-Warnsignale erfassen, aber visuelles Urteil nicht durch Regex ersetzen.
- Mobile-Version auf 320/360 px, Tablet, Desktop und großem Desktop inspizieren; keine Textüberläufe oder unlesbaren Mockups.
- Prüfen, ob die Seite **mindestens drei deutlich erkennbare, projektspezifische Entscheidungen** besitzt (z. B. echte Produktgrafik, markenspezifische Typo-Strategie, kundenspezifische Informationsarchitektur). Dies ist ein **internes Design-Gate**, keine wissenschaftlich abgeleitete Metrik.

### Audit-Ausgabe pro Projekt

```text
ANTI-AI DESIGN AUDIT
BLOCK: 0 erforderlich
REWORK: [IDs + konkreter Fundort + Problem + überarbeitete Lösung]
WARN: [IDs + ggf. dokumentierte Ausnahme]
CLUSTER: [K01..K08 + auffällige Merkmalskombination]
IDENTITY: [3 spezifische Designentscheidungen mit Bezug auf Projekt]
COPY: [H1 / Subline / CTA auf Produktspezifik geprüft]
TRUST: [Badges, Logos, Testimonials und Zahlen verifiziert]
VISUAL: [Viewport-Checks, Screenshots, mobile Recomposition]
VERDICT: PASS / REWORK REQUIRED
```

**Abnahmeregel:** `PASS` nur bei `BLOCK = 0`, keinem unbegründeten schweren Cluster und bestandener Inhalts-/Responsive-/Accessibility-Prüfung. Wenn ein Screen weiter wie ein Generator-Template wirkt, trotz Checkliste den betreffenden Bereich neu gestalten.

---

## 13. Keine pauschalen Verbote: wichtige Schutzregeln

**Nicht als KI-Fehler markieren, wenn sinnvoll:** `Inter`, `Geist`, `Lucide`, `Heroicons`, `Cards`, `Bento`, `Purple`, `Cream`, `Gradient`, `Centered Hero`, `Serif`, `FAQ`, `Hamburger Menu`, `Tabs`, `Accordion`, `Dashboard Sidebar`, `Breadcrumbs`, `Tabellen`, `Dark Mode`, `Glassmorphism`.

**Ebenso kein Qualitätsbeweis:** `Brutalism`, `Asymmetry`, `Huge Typography`, `Cream`, `Terracotta`, `Fraunces`, `Photography`, `Editorial Layout`, `Organic Shapes`, `Animations`. Eine ungewöhnliche Website ist nicht automatisch eine gute Website.

### Legitimer Einsatz — Beispiele

- Eine Entwicklerplattform verwendet **Geist**, weil es im bestehenden Produkt-Designsystem festgelegt ist → **KEEP**.
- Ein Shop verwendet **drei gleich große Produktkarten**, weil genau drei Produkte direkt verglichen werden → **KEEP**.
- Eine App verwendet **Sparkles** für eine tatsächlich vorhandene Funktion mit einem funkelnden Effekt → **KEEP**.
- Ein Kulturmagazin nutzt **Fraunces + cremefarbenes Papier** als dokumentierte Identität → **KEEP**, solange nicht das gesamte K02-Preset unkritisch kopiert wird.
- Eine Dashboard-App nutzt **Sidebar, Tabellen, Statuschips** für reale Daten und Zustände → **KEEP**.
- Eine AI-Startup-Site verwendet **Violett**, weil es im vorhandenen Brand Guide steht → **KEEP**.

---

## 14. Quellen, Grenzen und Wartung

Diese Datei operationalisiert einen **Recherchebericht vom November 2026**. Quellen und ihre Aussagekraft:

1. [plagio.dev — *Which AI design tells hold up? We measured 247 sites*](https://plagio.dev/blog/ai-design-tells-measured) — konkrete Häufigkeiten; explorative, nicht peer-reviewte 247-Sites-Stichprobe. Nicht als universeller „AI-Detektor“ lesen.
2. [Anthropic — *Improving frontend design through Skills*](https://claude.com/resources/articles/improving-frontend-design-through-skills) — dokumentiert Modell-Defaults (Inter, Roboto, Purple-Gradients; auch Space Grotesk als Folge-Default).
3. [The New Yorker — *The A.I.-Design Aesthetic That's Taking Over the Internet* (24.06.2026)](https://www.newyorker.com/culture/infinite-scroll/the-ai-design-aesthetic-thats-taking-over-the-internet) — qualitative Beobachtungen zu Cream/Terracotta/Serif-Ästhetik.
4. [slop-detect — Muster-/Scan-Dokumentation](https://www.slop-detect.com/docs) — operationalisierte CSS-/Copy-Heuristiken, kein wissenschaftlicher Herkunftsnachweis.
5. [Goree et al. — *On the Homogenization of Web Design* (CHI 2021, PDF)](https://aux.engineering.ucsc.edu/publications/Goree_Doosti_Crandall_Su-HomogenizationWebDesign-CHI21.pdf) — allgemeiner Forschungsbefund zur Webdesign-Homogenisierung, **nicht** zu generativer KI.
6. [W3C — Web Content Accessibility Guidelines 2.2](https://www.w3.org/TR/WCAG22/) — verbindliche Orientierung für funktionales, zugängliches Design; geht Anti-KI-Stilurteilen vor.

**Pflege:** bei neuer Forschung Quellen und Stand aktualisieren; zwischen beobachteten Trends, empirischen Zählungen und eigenem Gestaltungsurteil unterscheiden. Pauschale Listen regelmäßig hinterfragen: Ein heute ungewöhnlicher Ersatzfont oder Stil kann morgen selbst zum Generator-Default werden.

**Dieses Dokument enthält bewusst nur Anti-Patterns.** Auswahlverfahren für konkrete Fonts, Farbpaletten, Icons, Formulierungen und externe Datenquellen gehören in separate Module (`typography.md`, `colors.md`, `icons.md`, `copywriting.md`, `creative-direction.md`). Das Haupt-`SKILL.md` kann diese Datei als verbindlichen Anti-Pattern-Katalog laden.
