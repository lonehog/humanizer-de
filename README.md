# Humanizer DE

Deutsche Ausgabe von [blader/humanizer](https://github.com/blader/humanizer) (Basis: v4.0.0).

Humanizer DE schreibt KI-generierte deutsche Texte so um, dass sie natürlich und nach dem eigenen Stil klingen, ohne Aussagen zu verändern. Der Skill baut auf Wikipedias [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) sowie typischen Mustern deutschsprachiger Sprachmodelle auf und funktioniert in Claude Code, Codex, Cursor, pi und jedem anderen Agenten mit Skill-Unterstützung.

**Vorher:**
> Ich freue mich riesig, heute verkünden zu dürfen, dass gemeinsame Entwürfe endlich da sind! 🚀 Monatelang ertrank unser eigenes Team in Dateien namens final_v7.docx — und wir wussten, dass es einen besseren Weg geben muss. Jetzt können zwei Personen gleichzeitig am selben Dokument arbeiten, wobei jede Änderung für beide live sichtbar ist. Das ist nicht nur ein Feature; es ist eine völlig neue Art der Zusammenarbeit. Kommentare bleiben exakt an dem Satz verankert, auf den sie sich beziehen, selbst wenn sich der Text darum herum weiterentwickelt. Und das Beste daran? Es ist ab heute in jedem Tarif verfügbar, völlig kostenlos. Lass das kurz sacken.

**Nachher:**
> Gemeinsame Entwürfe sind ab heute verfügbar. Monatelang haben wir selbst Dateien namens final_v7.docx hin- und hergeschickt, und irgendwann hat es gereicht. Jetzt können zwei Personen gleichzeitig dasselbe Dokument bearbeiten und sehen beim Tippen sofort, was die andere Person ändert. Kommentare bleiben an ihrem Satz, auch wenn sich der Text drumherum verschiebt. Die Funktion ist in jedem Tarif kostenlos.

Humanizer DE bearbeitet Texte für menschliche Leser. Ziel ist lesbare, natürliche Sprache, nicht das Umgehen von KI-Detektoren.

## Die fünf stärksten Muster

Das sind die häufigsten Anzeichen für KI-Texte im Deutschen. Humanizer DE korrigiert jedes davon schon beim ersten Auftreten:

1. **Nicht X, sondern Y:** „Das ist nicht nur ein Feature, es ist ein Paradigmenwechsel.“
2. **Einzeiler-Fazits:** „Lass das kurz sacken.“
3. **Sprüche, die tiefgründig klingen:** „Im Kern zählt allein ...“
4. **Inszenierter Anlauf:** „Tauchen wir ein.“ „Ehrlich gesagt?“ „Der schwierige Teil ist ...“
5. **Gegen niemanden argumentieren:** „Ich sage nicht, dass X, aber ...“

Insgesamt prüft Humanizer DE auf [26 Muster](#die-26-muster).

## Installation

Nach der Installation lässt sich der Skill direkt mit `/humanizer-de` aufrufen.

### Skills CLI (empfohlen)

```bash
npx skills add lonehog/humanizer-de --global
```

Lasse `--global` weg, um den Skill nur im aktuellen Projekt zu installieren. Mit `--agent <name>` oder `--agent '*'` steuerst du, welche Agenten ihn erhalten.

### Claude Code

```text
/plugin marketplace add lonehog/humanizer-de
/plugin install humanizer-de@humanizer-de
```

### pi

```bash
pi install git:github.com/lonehog/humanizer-de
```

### Manuell

Kopiere `SKILL.md` in den Skill-Ordner deines Agenten (zum Beispiel `~/.agents/skills/humanizer-de/SKILL.md` oder `~/.claude/skills/humanizer-de/SKILL.md`).

### Cursor

Nutzt `.cursor-plugin/plugin.json` und lädt die `SKILL.md` im Wurzelverzeichnis.

## Verwendung

Direkt über den Skill-Aufruf:

```
/humanizer-de

[deutschen Text hier einfügen]
```

Oder einfach im Gespräch:

```
Bitte humanisiere diesen deutschen Text mit humanizer-de: [dein Text]
```

Um eine Datei zu überarbeiten, gib den Pfad an:

```
Überarbeite den Text in docs/ankündigung.md mit humanizer-de
```

Humanizer DE liest die aktuelle Datei vor dem Bearbeiten vollständig von der Festplatte, auch wenn sie in derselben Sitzung erstellt wurde. In der Zusammenfassung steht, wie viele Abschnitte geprüft wurden und ob Teile ausgelassen werden mussten.

### Eigenen Stil treffen

Wenn das Ergebnis nach dir klingen soll, gib ein Schreibmuster mit:

```
/humanizer-de

Hier ist ein Beispiel meines Schreibstils:
[2-3 eigene Absätze einfügen]

Schreibe jetzt diesen Text um:
[KI-Text einfügen]
```

Humanizer DE übernimmt Rhythmus, Wortwahl, Zeichensetzung, Anredeform (*du*/*ihr*/*Sie*) und bewusste Eigenheiten aus dem Muster, einschließlich Gedankenstrichen, wenn du sie nutzt.

## Wie es funktioniert

Ein Sprachmodell schreibt jeweils das statistisch Wahrscheinlichste und wählt damit Standardformulierungen für ein möglichst breites Publikum. Menschen schreiben für ein konkretes Gegenüber und ein konkretes Thema. Jedes Muster in diesem Skill ist eine Form dieser Standardwahl: inszenierte Wichtigkeit statt Fakten, schematischer Rhythmus, aufgeblasene Sprache, schematische Formatierung, Chatbot-Reste oder Antworten, die Bekanntes neu erklären.

> „LLMs use statistical algorithms to guess what should come next. The result tends toward the most statistically likely result that applies to the widest variety of cases.“
> Wikipedia, [„Signs of AI writing“](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)

Humanizer DE markiert zuerst alle gefundenen Muster, vom stärksten abwärts. Danach entsteht ein Entwurf, in dem Sätze und Absätze nach Bedarf zusammengeführt, getrennt oder umgestellt werden. Vor der Endfassung prüft der Skill, ob alle Fakten, Zahlen, Namen, Daten und Beziehungen erhalten geblieben sind.

Bei eingefügtem Text zeigt Humanizer DE den ersten Entwurf, eine kurze Liste noch vorhandener Muster und die Endfassung. Im Dateimodus ändert der Skill nur den Fließtext und lässt Code, Daten, Frontmatter und Linkziele unangetastet. Persönliche Texte behalten Meinung und Haltung; Fachtexte bleiben schlicht und sachlich. Informelle Texte (Chats, Kommentare, Rants, wütende Bewertungen) werden erst ab zwei unabhängigen Mustern umgeschrieben, und Ärger bleibt in voller Stärke erhalten.

## Die 26 Muster

Die Muster sind von stark und häufig nach schwach sortiert. Die ersten fünf werden beim ersten Auftreten korrigiert. Muster mit dem Hinweis *allein schwach* greifen erst, wenn weitere Signale im selben Abschnitt auftreten.

### A. Inszenieren statt sagen

| # | Muster | Vorher | Nachher |
|---|--------|--------|---------|
| 1 | **Nicht X, sondern Y** | „Es geht nicht nur um X, sondern um Y“, „Das bedeutet nicht X. Es bedeutet Y.“ | Punkt direkt aussprechen |
| 2 | **Einzeiler-Fazits und dramatische Fragmente** | „Das ist der eigentliche Gewinn.“ nach jedem Abschnitt; „Keine Vorlieben. Keine Nostalgie.“ | Wiederholende Fazits streichen; Fragmente zu konkretem Satz verbinden |
| 3 | **Sprüche, die tiefgründig klingen** | „Im Kern zählt allein ...“, „Symmetrie ist die Sprache des Vertrauens“ | Spruch durch konkrete Aussage ersetzen |
| 4 | **Inszenierter Anlauf vor der Aussage** | „Tauchen wir ein“, „Ehrlich gesagt?“, „Der schwierige Teil ist ...“ | Anlauf streichen und Punkt nennen; „der Teil“ konkret benennen |
| 5 | **Gegen niemanden argumentieren** | „Dabei geht es nicht vorrangig um ...“, „Ein verlockender Ansatz wäre ...“ | Ungestellte Einwände und Scheinalternativen streichen |

### B. Rhythmus nach Schema

| # | Muster | Vorher | Nachher |
|---|--------|--------|---------|
| 6 | **Erzwungene Dreiergruppen** | „Innovation, Inspiration und Impulse“; drei Beispiele plus Moral | Nur so viele Punkte nennen, wie der Inhalt braucht |
| 7 | **Wiederholte Satzanfänge** | „Sie musterte ... Sie musterte ... Sie prägte ...“ | Sätze verbinden oder Subjekt wechseln |
| 8 | **Gedankenstriche als Universalkleber** (*allein schwach*) | „die Regelung — ohne Vorwarnung — betrifft —“ | Punkt, Komma, Doppelpunkt oder Klammern nutzen; Schreibmuster beachten |
| 9 | **Gestapelte Abschwächungen** (*allein schwach*) | „könnte möglicherweise durchaus argumentieren“ | Nur belegte Einschränkungen behalten |
| 10 | **Unnatürliche Bindestriche und falsche Getrenntschreibung** (*allein schwach*) | „hoch-qualitativ“, „Nutzer Erfahrung“, „daten-getrieben“ | Normale deutsche Komposita zusammenschreiben |
| 11 | **Passiv, Nominalstil und fehlende Handelnde** (*allein schwach*) | „Es erfolgt eine Sicherung der Ergebnisse“ | Aktiv formulieren und Handelnde nennen |

### C. Aufblähung und geliehene Autorität

| # | Muster | Vorher | Nachher |
|---|--------|--------|---------|
| 12 | **Überstrapazierte KI-Wörter** | „eintauchen ... Zeugnis ... Landschaft ... nahtlos“ | Schlichte Wörter verwenden |
| 13 | **Aufgeblasene Bedeutung** | „wegweisender Moment“, „Trotz Herausforderungen floriert ...“, „Die Zukunft sieht vielversprechend aus“ | Fakt behalten, Pathos streichen; beim letzten Fakt enden |
| 14 | **Vage Verbindung oder Zuordnung** | „verbunden mit der Führung von“, „im Zusammenhang mit“ | Konkrete Beziehung benennen, wenn bekannt |
| 15 | **Hohle Partizipial- und Nebensatz-Anhängsel** | „..., was die tiefe Verbundenheit widerspiegelt“ | Nur behalten, was die Quelle wirklich stützt |
| 16 | **Werbesprache** | „eingebettet in die atemberaubende Region“ | Nüchtern beschreiben, was die Sache ist |
| 17 | **Geliehene Autorität** | „Experten gehen davon aus ...“, „zitiert in NYT, BBC, FT und The Hindu“ | Echte Quelle mit Aussage nennen oder streichen |
| 18 | **Umständliche Ersatzverben statt sein und haben** | „fungiert als ... verfügt über ... wartet auf mit“ | „ist ... hat“ |

### D. Formatierung nach Schema

| # | Muster | Vorher | Nachher |
|---|--------|--------|---------|
| 19 | **Fettdruck als Dekoration** | „**OKRs**, **KPIs**“; „**Leistung:** Die Leistung wurde gesteigert“ | Fettdruck streichen; gelabelte Liste in Fließtext umwandeln |
| 20 | **Dekorative Überschriften** | „Strategische Verhandlungen Und Globale Partnerschaften“, „🚀 Startphase:“ | Deutsche Großschreibung; Emojis und Pfeile streichen; Inhalt benennen |
| 21 | **Typografisch falsche Anführungszeichen** (*allein schwach*) | `sagte “das Projekt”` | `sagte „das Projekt“` oder `sagte "das Projekt"` |

### E. Reste aus Chat und Entwurf

| # | Muster | Vorher | Nachher |
|---|--------|--------|---------|
| 22 | **Chatbot-Reste** | „Tolle Frage! ... Ich hoffe, das hilft dir weiter!“ | Rahmen entfernen, Inhalt behalten |
| 23 | **Wissensgrenzen-Hinweise und Vermutungen** | „Obwohl Details nicht umfassend dokumentiert sind, scheint es ...“ | Knapp sagen, was die Quellen nicht hergeben, oder streichen |
| 24 | **Überschrift im ersten Satz wiederholt** | „## Ladezeit“ + „Geschwindigkeit zählt.“ | Die Überschrift allein stehen lassen |
| 25 | **Über das Dokument schreiben statt über das Thema** | „wurde hinzugefügt, um zu ersetzen ...“, „Die folgende Tabelle vergleicht ...“ | Über das Thema schreiben; Konvention nur erklären, wenn nötig |

### F. Für die falsche Leserschaft schreiben

| # | Muster | Vorher | Nachher |
|---|--------|--------|---------|
| 26 | **Erklären, was das Gegenüber schon weiß** | Eine Antwort, die Diagnose und Belege vor der Entscheidung abspult | Mit der Entscheidung beginnen; Diagnose gehört ins Ticket |

## Vollständiges Beispiel

**Vorher (KI-klingend):**
> Ich habe letzten Oktober fünf unvergessliche Tage in Lissabon verbracht, und lass mich dir eines sagen — diese Stadt hat mein Herz im Sturm erobert. Schon als ich in mein charmantes Hotel hoch oben im historischen Viertel Alfama eincheckte, wusste ich, dass ich an einem wirklich besonderen Ort war.
>
> Ja, die berühmten Hügel sind anspruchsvoll — mit unzähligen Treppen zwischen meinem Hotel und allem anderen haben meine Beine es definitiv gespürt! — aber jeder Aufstieg belohnt dich mit atemberaubenden Panoramablicken, die jede Mühe wert sind.
>
> Keine Reise wäre komplett ohne eine Fahrt mit der legendären Tram 28, eine etwa vierzigminütige Tour gemeinsam mit vielen Mitreisenden, die alle die Magie einfangen wollten. Und das Essen? Einfach himmlisch. Während die Pastéis de Nata bei Pastéis de Belém ein geliebter Nationalschatz sind, stammte mein absoluter Favorit aus einem echten Geheimtipp in Graça, noch warm aus dem Ofen.
>
> Aber was Lissabon wirklich besonders macht, sind nicht nur die Sehenswürdigkeiten — es ist das Gefühl. Geh nur ein oder zwei Straßen oberhalb der großen Plätze entlang und du entdeckst eine ruhigere, authentischere Seite der Stadt, die dich einlädt, langsamer zu werden und jeden Moment zu genießen.
>
> Natürlich bietet das unverzichtbare Castelo de São Jorge beeindruckende Ausblicke über die Dächer. Die Warteschlangen können lang sein, aber das Erlebnis lohnt sich für jeden Geschichtsfan und neugierigen Reisenden.
>
> Würde ich wiederkommen? Auf jeden Fall — beim nächsten Mal im Frühling und mit besseren Schuhen! Lissabon ist nicht nur ein Ort zum Besuchen; es ist ein Ort zum Immer-wieder-Verlieben. ✨

**Nachher:**
> Im Oktober war ich fünf Tage in Lissabon. Mein Hotel lag oben in Alfama, mit jeder Menge Treppen zwischen dem Eingang und dem Rest der Stadt. Meine Beine haben jede einzelne Stufe gemerkt, aber der Blick von oben hat es wieder wettgemacht.
>
> Alle empfehlen die Tram 28, also bin ich mitgefahren. Die Fahrt dauerte rund vierzig Minuten, und fast der ganze Wagen bestand aus anderen Touristen, die aus dem Fenster fotografierten.
>
> Die berühmten Pastéis de Nata gibt es bei Pastéis de Belém. Das beste habe ich aber in einem kleinen Laden in Graça gegessen, noch warm aus dem Ofen.
>
> Am liebsten mochte ich Lissabon ein, zwei Straßen oberhalb der großen Plätze, wo es ruhiger wird und niemand es eilig hat. Vom Castelo de São Jorge hat man einen guten Blick über die Dächer, muss dafür aber lange anstehen.
>
> Ich würde wieder hinfahren, nächstes Mal im Frühling und mit besseren Schuhen.

## Quellen

- [blader/humanizer](https://github.com/blader/humanizer) (v4.0.0) ist die englische Vorlage dieses Skills.
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (gepflegt vom [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)) ist die Grundlage der Musterliste.
- El Attar, Dönmez, Maurer und Falenska, [„A Systematic Analysis of Linguistic Features in AI-Generated English Text Detection Across Domains and Models“](https://arxiv.org/abs/2606.04177) (2026) belegt, dass sich viele Signale je nach Modell und Textsorte verändern.

## Versionsverlauf

Siehe [CHANGELOG.md](CHANGELOG.md).

## Lizenz

MIT
