# Präsentationen, Dokumente und Diagramme – Quellenauszug

    > Nicht alle genannten Muster sind wissenschaftlich als KI-Fingerabdrücke belegt. Nutze sie als Qualitätsfragen: eine präzise Aussage pro Folie, korrekte und nachvollziehbare Daten, keine unbelegten Beweise, editierbare Diagramme, konsistente Semantik. Lesbarkeit und Formatkonventionen gehen vor Stilregeln.

    ## Präsentationen, Dokumente und Diagramme: gleiche Bausteine, gleiche Schwächen

Für Folien gibt es keine Häufigkeitsmessung; fast alle Quellen verkaufen selbst KI-Folienwerkzeuge (Moda, Plus AI, Alai, Gamma, Beautiful.ai) oder Designdienste und haben ein Interesse daran, fremde Ausgaben „generisch“ zu nennen. Ihre Listen decken sich trotzdem weitgehend. Gamma räumte im Oktober 2026 selbst ein, dass Beschwerden über „sameness“ und „AI smell“ seit Anfang 2026 zunahmen, und baute den Editor um, weil der alte nur „a limited set of design components“ kannte ([SiliconANGLE](https://siliconangle.com/2026/10/06/exclusive-gamma-revamps-presentation-platform-to-make-output-look-more-human/)). Folien aus Claude- oder ChatGPT-HTML bestehen aus denselben Web-Komponenten wie KI-Webseiten und tragen deren Muster. Den stärksten Beleg in diesem Bereich liefert eine Studie zu Infografiken: **99 von 100** mit Nano Banana Pro erzeugten Infografiken enthielten mindestens ein irreführendes Element; erfundene Daten und innere Widersprüche fielen stärker auf als in menschlichen Web-Charts ([Keck & Stöckl, AVI 2026](https://pure.fh-ooe.at/en/publications/when-ai-lies-with-charts-misleading-infographics-in-text-to-image/)). Das Publikum nutzt KI dennoch breit: In einer Canva-Umfrage beginnen 51 % jede Präsentation mit einem KI-Entwurf, 68 % meinen, ein KI-Deck könne der Präsentation schaden ([TechIntelPro über Canva](https://techintelpro.com/news/ai/enterprise-ai/ai-can-design-slides-but-cant-fix-stage-fright-canva-study-finds)).

### Folien-Layout

| Muster | Beispiel | Warum KI das macht (kurz) | Stattdessen | Beleg |
|---|---|---|---|---|
| Drei gleiche Spalten mit Icon | Titel plus drei Karten, je Icon, Überschrift, zwei Zeilen | „averaging effect“: häufigstes Raster | Layout nach Inhaltstyp (Vergleich, Abfolge, Einzelzahl) | Praxis: [Moda](https://moda.app/blog/ai-slide-tools-generic-output), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Karten überall, verschachtelt, alles zentriert | „Cards Everywhere“, „Nested Cards“, „Center Everything“, „Uniform Spacing“ | kleine Komponentenauswahl | Container weglassen, linksbündig, Asymmetrie | Praxis: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Akzentbalken und Versal-Label | farbiger Balken an jedem Block, Versal-Label über der Überschrift; wechselnde Akzentfarben machen aus zwei Farben sechs | Template-Chrom | Weißraum, Abschnittskennung im Master | Praxis: [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Dashboard-Folie | Reihe übergroßer Kennzahlkacheln, sechs Zahlen gleich gewichtet | lädt zu erfundenen runden Zahlen ein | eine Aussage pro Datenfolie, ein natives Diagramm mit echten Daten | Praxis: [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop) |
| Gleiche Dichte auf jeder Folie | gleiche Textbreiten, gleiches Kartenlayout, kein Tempo; ab Folie 3 repetitiv | Folien isoliert generiert, keine Dramaturgie | Bogen planen: starker Einstieg, dichter Mittelteil, ruhiger Schluss; einmal bewusst brechen (Vollbild, ein Wort) | Praxis: [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made), [Gamma](https://gamma.app/explore/content/guides/what-ai-makes-presentations-that-dont-look-ai-generated) |
| Gleiches Layout für jeden Inhalt | Vergleich sieht aus wie Zeitstrahl; Bild immer an derselben Stelle | Layoutlogik unabhängig vom Inhalt | Form folgt Aussage | Praxis: [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made), [Gamma](https://gamma.app/explore/content/guides/what-ai-makes-presentations-that-dont-look-ai-generated) |
| Flache Hierarchie, überfüllt | ähnliche Schriftgrößen und Gewichte, jede Fläche gefüllt | Vollständigkeit vor Klarheit | ein dominantes Element pro Folie | Praxis: [Beautiful.ai](https://www.beautiful.ai/blog/ai-can-build-slides-fast--but-great-presentations-still-need-design-rules), [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made) |
| Betonung an der falschen Stelle | Copilot hebt Nebensache hervor, die eigentliche Zahl bleibt klein; Rückfall auf den Folienmaster | schwache Vorlage (hart codierte Farben, Textfelder statt Platzhalter) | Vorlage mit Platzhaltern und Beispielfolien | Praxis: [SlideGenius](https://www.slidegenius.com/blog/copilot/copilot-powerpoint-limitations) |
| Nummerierung ohne Reihenfolge | 01, 02, 03 auf gleichrangigen Punkten | Schablone | Nummern nur bei echter Abfolge | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list), [Capital & Compute](https://capitalandcompute.net/blog/fix-ai-slop-design/) |
| Trennlinien und Deko-Vollbilder | identische Linien zwischen allen Abschnitten; randlose Bilder ohne Information | Deko | Weißraum; Bild nur mit Aufgabe | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Standardfolien-Abfolge | Agenda, drei Säulen, Kennzahlreihe, Zeitstrahl mit Punkten, drei Karten, CTA | Komponentenvorrat | Abfolge aus der Argumentation | unbelegt als KI-Merkmal (Abfolge als Ganzes) |

### Farbe, Schrift und Effekte auf Folien

| Muster | Beispiel | Warum KI das macht (kurz) | Stattdessen | Beleg |
|---|---|---|---|---|
| KI-Palette | Lila-Blau-Verlauf, ausgewaschenes Blau, Cyan auf Navy, Neon auf Dunkel; SlidesGPT-Themen weiß oder lila | Mittelwert über Vorlagen | Markenfarben: ein Hintergrund, ein bis zwei Akzente | Praxis: [Moda](https://moda.app/blog/ai-slide-tools-generic-output), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [Anthropic-Skill](https://www.mintlify.com/anthropics/skills/reference/frontend-design) |
| Creme mit gedämpftem Rot (2026) | warmer Creme-Grund mit gedämpftem Rot, über fremde Decks hinweg, kollidiert mit der Marke | neuer Default nach Lila-Verbot | Markenpalette oder bewusste Dreifarbpalette | Praxis: [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop) |
| Glas, Glow, weiche Schatten | Glassmorphism, Leuchtrand, Standard-Schlagschatten auf runden Rechtecken | Effekt ersetzt Entscheidung | flach und klar; wenn Schatten, dann einer, einheitlich | Praxis: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list); Gegenposition: [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made) empfiehlt einen dezenten Schatten |
| Einheitlicher Radius | alle Elemente gleich stark gerundet | Default | Radius-System | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Standardschriften | Inter, Roboto, Arial, Open Sans, Systemschrift; Space Grotesk als „Alternative“ | sichere Wahl | charaktervolle Display-Schrift plus ruhige Lesetext-Schrift, oder Markenschrift | Praxis: [Anthropic-Skill](https://www.mintlify.com/anthropics/skills/reference/frontend-design), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Serifen-Kursiv-Schnörkel | serifenloser Titel mit angehängter kursiver Serifenphrase, auf Titel-, Abschnitts- und Inhaltsfolien | 2026er Geschmacksformel | eine Familie, Größe und Stärke pro Textebene | Praxis: [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop) |
| Fette Serife überall | jede Überschrift in schwerer Serife | Trend als Default | bewusste Wahl | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Verlaufs- und Neontext | Titel oder Kennzahl mit Farbverlauf oder Leuchten | „Impact“ | Gewicht und Größe | Praxis: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Überschriften wie Prompts | Titel, die wie eine Anweisung an ein Modell klingen | Prompt sickert durch | Aussagetitel | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Weitere Schriften und Farben | Poppins, Montserrat, Teal | Template-Ökosysteme | wie oben | unbelegt als KI-Merkmal |

### Icons und Bilder auf Folien

| Muster | Beispiel | Warum KI das macht (kurz) | Stattdessen | Beleg |
|---|---|---|---|---|
| Icon über jeder Überschrift | großes rundes Icon über jedem Spaltentitel | Kartenschablone | Icons nur, wo sie etwas erklären | Praxis: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns), [Moda](https://moda.app/blog/ai-slide-tools-generic-output) |
| Emoji als Icon | 🚀 im Folientitel | kein Icon-Asset | SVG-Icon oder keins | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Gemischte Iconstile | gefüllte Illustration neben Linien-Icon, wechselnde Strichstärken | Quellen gemischt | ein Set; Icon-Gewicht passend zur Schrift | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list), [Alai](https://getalai.com/blog/make-ai-slides-look-designer-made) |
| Stock- und KI-Fotos ohne Zweck | generische Bilder, KI-Fotos mit verzerrter Anatomie | Fläche füllen | eigene Fotos, Screenshots, echte Arbeitsbeispiele | Praxis: [Gamma](https://gamma.app/explore/content/guides/what-ai-makes-presentations-that-dont-look-ai-generated), [Beautiful.ai](https://www.beautiful.ai/blog/ai-can-build-slides-fast--but-great-presentations-still-need-design-rules), [SiliconANGLE](https://siliconangle.com/2026/10/06/exclusive-gamma-revamps-presentation-platform-to-make-output-look-more-human/) |
| Schwebende Deko-Formen, Platzhalterbild | Kreise und Blobs, graues Bildfeld | Template-Rest | weglassen | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| 3D-Blob-Illustrationen auf Folien | glänzende 3D-Formen | Bildgenerator-Standard | siehe Bilder-Kapitel | unbelegt für Folien |

### Diagramme, Infografiken und Charts

| Muster | Beispiel | Warum KI das macht (kurz) | Stattdessen | Beleg |
|---|---|---|---|---|
| Irreführende Infografik | erfundene Daten, inkonsistente Kodierung, falscher Diagrammtyp, unvollständige Achsen, irreführende Rahmung | Bildmodell erzeugt plausible Form ohne Datenbasis | Diagramm aus echten Daten mit Diagrammwerkzeug, nicht als Bild generieren | Studie: [Keck & Stöckl, AVI 2026](https://pure.fh-ooe.at/en/publications/when-ai-lies-with-charts-misleading-infographics-in-text-to-image/) (99 von 100) |
| Runde Zahlen überall | 50 %, 3×, 10.000 | wirken erfunden | exakte Werte mit Quelle | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list), [Plus AI](https://plusai.com/blog/how-to-make-ai-slides-that-dont-look-like-ai-slop) |
| Dekorative Mini-Charts | Sparklines ohne Daten | Deko | echte Daten oder nichts | Praxis: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Standard-Chartstil | Library-Farben und Defaults | keine Anpassung | Markenfarben, direkte Beschriftung | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Fake-Markennamen | TechCorp, Acme Inc. in Beispieldaten | Platzhalter | echte oder neutral benannte Daten | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Schlecht gestaltete Charts in Launch-Material | GPT-5-Launch-Charts als „chart crimes“ | keine Prüfung | Achsen und Proportionen prüfen | Praxis: [Carta](https://carta.com/data/linkedin-gpt5-chart-crimes-still-exists/) |
| Typografisches Uncanny Valley | dasselbe Prozentzeichen unterschiedlich gerendert, schwankende Grundlinien, Laufweite und Strichstärken | Text als Bild generiert | Text als echter Text setzen | Praxis: [Venngage](https://venngage.com/blog/ai-slop-in-design/) |
| Überfüllung und Wiederkehr-Möbel | Fotos, Icons, Badges, Checklisten, Testimonials, mehrere CTAs; Pinselstrich-Banner, Kreis-Icons, Infoboxen, Trennlinien | „richness as finish“ | Weißraum, ein Fokus | Praxis: [Venngage](https://venngage.com/blog/ai-slop-in-design/), [Mika Reyes](https://mikareyes.com/ai/how-to-spot-ai-made-graphic-design-and-posters.md) |
| Stilbruch im Bild | flache Vektorblöcke neben fotorealistischem 3D-Objekt neben rauer Schrift; mehrere Schriftarten ohne Logik | Stile gemittelt | ein Darstellungsstil | Praxis: [Mika Reyes](https://mikareyes.com/ai/how-to-spot-ai-made-graphic-design-and-posters.md) |
| Winzige wiederholte Texte | Tabellenzeile in Kleinstschrift fünfmal wiederholt | Musterfüllung | Inhalt prüfen | Praxis: [Mika Reyes](https://mikareyes.com/ai/how-to-spot-ai-made-graphic-design-and-posters.md) |
| Einheitliches Korn und Mikrodetail (GPT Image 2) | gleiche Körnung auf Papier, Glas, Haut, Metall; überladene Details an Labels und Verbindern | Detailreichtum als Qualitätsersatz | ruhige Flächen, Material-gerechte Textur | Praxis: [DEV](https://dev.to/jacob_is_surfing/why-gpt-image-2-infographics-often-look-ai-generated-2eeh) |
| LinkedIn-Slides aus Canva AI oder NotebookLM | auf den ersten Blick ordentlich, bei genauerem Hinsehen Fehler und Unsinn | Generierung ohne Prüfung | jede Aussage gegen Quelle prüfen | Praxis: [t3n](https://t3n.de/news/ki-bilder-social-media-anleitung-slop-vermeiden-1760151/) |
| Verstümmelter Text in Infografiken | Buchstabensalat | 2023/2024er Bildmodelle | veraltet als Merkmal, Text trotzdem setzen statt generieren | Praxis (veraltet): [imgkey](https://imgkey-com.pages.dev/ai-image-tells/) |
| Generische Diagrammformen | Nabe mit Speichen, Trichter, Kreislaufpfeile über jedem Text; Pfeile ohne Bedeutung; Donut für alles; beige ChatGPT-Infografik | Formvorrat der Text-zu-Diagramm-Werkzeuge | Form nach Logik der Aussage | unbelegt |

### Dokumente und PDFs

| Muster | Beispiel | Warum KI das macht (kurz) | Stattdessen | Beleg |
|---|---|---|---|---|
| Betonungsepidemie | Fett in fast jedem Absatz, jeder Bullet mit fettem Label, Überschriften alle zwei bis drei Absätze | Rater belohnten Formatierung; Markdown-Training | Betonung selten und gezielt | Praxis: [aismells](https://aismells.pages.dev/emphasis-epidemic.html) |
| Infobox mit Seitenstreifen | Callout mit dickem farbigem Rand links | „Lazy Border Accents“ | Kernaussage in den Text | Praxis: [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Emoji-Überschriften | „📊 Ergebnisse“, „🎯 Ziele“ | Chat-Stil | Überschrift ohne Emoji | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Trennlinie zwischen allem | Linie nach jedem Abschnitt | Deko | Abstand | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list) |
| Räusper-Einleitungen | Abschnittsintro wiederholt die Überschrift | Redundanz | direkt mit Inhalt beginnen | Praxis: [ux-skill](https://github.com/Laith0003/ux-skill/wiki/Anti-AI-slop-ban-list), [Impeccable](https://www.mintlify.com/pbakaus/impeccable/concepts/anti-patterns) |
| Key-Insight-Boxen und Tabellenflut | „💡 Key Insight“-Kästen, Tabellen für drei Werte | Chat-Formatierung | Fließtext | unbelegt |
| HTML-Export-Optik | PDF aus Chat-HTML mit Karten, Verlaufstitel, Emoji-Überschriften | Web-Komponenten im Dokument | Dokumentvorlage statt Webseite | unbelegt (Ableitung aus den Folien-Mustern) |

