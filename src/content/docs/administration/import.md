---
title: "Katalon: Metadaten- und Medienimport"
---

## Zweck

Der Metadatenimport dient der Massenerfassung von Datensätzen aus tabellarischen, XML-basierten oder feldbasierten Quelldaten. Typische Anwendungsfälle:

- Migration aus einem Altsystem (Excel-Listen, Access-Datenbanken als CSV-Export)
- Initialerfassung von Beständen aus vorhandenen Inventartabellen
- Übernahme von extern erstellten Metadatenlisten

Der Importer legt neue Datensätze an und kann bestehende Datensätze je nach Upsert-Strategie `skip`, `merge` oder `replace` behandeln.

Der Importer ist in der Admin-UI unter **Importer** erreichbar.

## Vokabulare importieren

Für kontrollierte Vokabulare im Importer den Reiter **Vokabulare** öffnen. Zuerst das Zielvokabular wählen, dann eine CSV-, TSV- oder JSON-Datei hochladen. Bei CSV und TSV die Spalten auf **ID**, **Parent-ID**, **Label** oder bei Relationstypen auf **Gegenrichtung** mappen. Ein **Dry-Run** zeigt die geplanten Änderungen, bevor der Import sie schreibt. Relationstypen sind flach und haben keine Parent-ID.

Eigene Felder des Vokabulars (z. B. GND oder Wikidata als Normdatenfelder) erscheinen im Mapping unter **Felder des Vokabulars**. Bei Normdatenfeldern genügt die URL (z. B. `https://d-nb.info/gnd/4010427-8`) oder die nackte ID; die URL muss zur Quelle des Feldes passen. Wiederholbare Felder trennen mehrere Werte mit `|` oder `;`. Ungültige Werte meldet der Dry-Run zeilenweise. JSON- und SKOS-Import befüllen diese Felder nicht.

:::note[Verfügbar ab Version 1.51.0]
Felder des Vokabulars im CSV-Import.
:::

---

## Unterstützte Formate

| Eigenschaft | Details |
|---|---|
| Dateiformate | CSV, TSV, Excel (.xlsx), XML, MARC 21, PICA+, allegro-C (siehe [Feldbasierte Formate](#feldbasierte-formate)) |
| Zeichenkodierung | UTF-8 (mit oder ohne BOM); Windows-1252 und ISO-8859-1 werden erkannt, im Mapping-Schritt anzeigbar und umstellbar |
| Trennzeichen | Automatische Erkennung: Komma (`,`), Semikolon (`;`), Tabulator (`\t`), Pipe (`\|`) |
| Kopfzeile | Pflicht — erste Zeile wird als Spaltennamen interpretiert |
| Maximale Gesamtgröße | 500 MB pro Upload-Anfrage (Betreiber-Konfiguration `importer_max_upload_size_mb`); bei mehreren XML-Dateien zählt ihre Summe |
| XML | Zwei-Schritt-Flow: Upload, dann Record-Element wählen |

Die Trennzeichenerkennung analysiert die ersten 4 KB der Datei und wählt das häufigste Zeichen aus den unterstützten Trennzeichen.

---

## Feldbasierte Formate

:::note[Verfügbar ab Version 1.53.0]
Import von MARC 21, PICA+ und allegro-C.
:::

| Format | Varianten | Selektor im Mapping |
|---|---|---|
| MARC 21 | ISO 2709 (`.mrc`, `.marc`), MARCMaker (`.mrk`) | `001`, `245$a`, `LDR` |
| PICA+ | normalisiert, binär, Importformat, Plain (`.pp`, `.pica`, `.plain`) | `003@$0`, `021A$a`, `209A/01$a` |
| allegro-C | Grunddatei (`.alg`), externe Datei (`.adt`, `.cdt`) | `#00`, `#20`, `#245$a`; Untersätze `1/#20` |

Das Format erkennt Katalon am Dateiinhalt. MARCXML läuft über den XML-Import.

- **Ablauf:** wie bei CSV in vier Schritten. Jeder Selektor ist eine Zeile der Mapping-Tabelle, der Beispielwert stammt aus dem ersten Datensatz, der das Feld enthält.
- **Wiederholte Felder** werden zu mehreren Werten. Ordnest du Unterfelder desselben Feldes den Subfeldern eines Containers zu (z. B. `700$a` und `700$4`), bleiben sie je Feldvorkommen zusammen. Das gilt für Unterfelder, die je Feld höchstens einmal vorkommen.
- **MARC-Bedeutung:** Unter gängigen Selektoren steht im Mapping die Bedeutung, z. B. `245$a` „Titel: Haupttitel“ und `100$a` „Hauptperson (Urheber): Name“.
- **MARC-Indikatoren:** Trägt ein Feld in der Datei unterschiedliche Indikatoren, gibt es zusätzlich Selektoren wie `264_#1$c` (`#` steht für ein Leerzeichen).
- **allegro-Kategorien** erscheinen unter ihrer Nummer. Die Bedeutung ergibt sich aus der Konfiguration deiner allegro-Datenbank. Untersätze gehören zum Hauptdatensatz und tragen ihre Stufe als Präfix.
- **allegro-Steuerzeichen** wie `¬` (Nichtsortierzeichen) entfernst du mit dem Transform `replace`. `.alg`-Dateien werden mit dreistelligen Kategorien gelesen.
- **Zeichenkodierung:** MARC liest UTF-8 und MARC-8 (laut Leader). Bei PICA+ und allegro lässt sie sich im Mapping-Schritt umstellen, auch auf DOS (CP437, CP850). Einzelne OstWest-Sonderzeichen ersetzt du mit `replace`.
- **Fehlerhafte Datensätze** stoppen den Upload mit einer Meldung samt Datensatznummer.
- PICA-Daten bitte als PICA+ exportieren.

---

## Schritt-für-Schritt: Upload → Mapping → Probelauf → Import

### Schritt 1: Upload

1. Im oberen Bereich des Importers den **Ziel-Typ** wählen (Objekte, Entitäten, Orte, Occurrences). Dieser bestimmt, welche Felder im Mapping-Schritt zur Verfügung stehen.
2. Die Datei per Drag & Drop in den Upload-Bereich ziehen oder durch Klick auswählen.
3. Nach dem Upload zeigt der Importer: Anzahl der erkannten Zeilen, Liste der Spaltenköpfe, Vorschau der ersten fünf Zeilen.

#### Neuen Import beginnen

Der Importer merkt sich Mapping, Optionen und neu anzulegende Felder im Browser, auch nach dem Neuladen. Über **Neuer Import** neben der Schrittanzeige lässt sich dieser Stand verwerfen. Ab Schritt 2 fragt Katalon vorher nach, weil Mapping und neu anzulegende Felder verloren gehen.

:::note[Verfügbar ab Version 1.47.0]
Zuvor gab es den Knopf nur nach abgeschlossenem Import. Außerdem erschien ein neu anzulegendes Feld nach mehrfachem Anwenden einer Mapping-Datei oder nach dem Neuladen mehrfach im Mapping-Dropdown; es steht dort jetzt nur noch einmal, und „(neu)“ trägt nur ein noch nicht angelegtes Feld.
:::

Wenn der Upload fehlschlägt:
- Datei oder Summe der gemeinsam gewählten Dateien ist größer als 500 MB → Upload aufteilen
- Dateiformat nicht unterstützt → CSV, TSV, Excel, XML, MARC 21, PICA+ oder allegro verwenden
- Umlaute falsch → im Mapping-Schritt unter **Zeichenkodierung** die richtige Kodierung wählen oder die Datei als UTF-8 speichern

### Schritt 2: Mapping

:::note[Verfügbar ab Version 1.49.0]
Bei CSV- und TSV-Dateien zeigt der Mapping-Schritt oben die **Zeichenkodierung** (UTF-8, Windows-1252 oder ISO-8859-1) und ob sie automatisch erkannt oder von Hand geändert wurde. Sehen Umlaute falsch aus, stellen Sie die Kodierung um: Katalon liest die Datei neu und setzt die Zuordnung zurück, weil sich die Spaltennamen ändern. Der Probelauf warnt, wenn Ersatzzeichen (�) in den Daten stehen.
:::

Das Mapping bestimmt, welcher Quell-Selector welchem Katalon-Feld entspricht. Bei CSV und Excel ist der Selector eine Spalte, bei XML ein Elementpfad.

Die Mapping-Tabelle zeigt:
- **Quell-Selector**: Spaltenname oder XML-Elementpfad aus der Datei
- **Beispielwert**: Inhalt der ersten Datenzeile in dieser Spalte
- **Katalon-Feld**: Dropdown mit allen Feldern des gewählten Typs

Für jede Spalte kann entweder ein Katalon-Feld gewählt oder **— ignorieren —** ausgewählt werden. Ignorierte Spalten werden nicht importiert.

Pflichtfelder sind in der Dropdown-Liste mit einem Stern (`*`) gekennzeichnet.

Unterstützte Transformationsschritte pro Spalte:

- `split`
- `replace`
- `regex_extract`
- `trim`
- `vocab_map`
- `expression`

#### Mapping-Vorlagen speichern und wiederverwenden

Ein fertig konfiguriertes Mapping lässt sich als **Vorlage** in der Datenbank speichern und bei einem späteren Import erneut laden — nützlich für wiederkehrende Importquellen mit gleichbleibender Spaltenstruktur (z. B. ein Sammlungsverwaltungssystem, das regelmäßig CSV-Exporte liefert).

- **Vorlage speichern** öffnet einen Dialog mit Namensfeld; bestehende Vorlagen können unter demselben Namen aktualisiert oder als neue Vorlage angelegt werden.
- **Vorlage laden** listet gespeicherte Vorlagen für den aktuell gewählten Ziel-Typ.
- Beim Prüfen und Importieren gilt genau das sichtbare Mapping. Spalten einer Vorlage, die in der hochgeladenen Datei fehlen, bleiben außen vor. Ein neuer Upload beginnt ohne geladene Vorlage, sodass **Vorlage speichern** eine neue Vorlage anlegt. (ab Version 1.52.0)
- Vorlagen sind an Objekte, Entitäten, Orte oder Occurrences gebunden; das Mapping wird beim Laden über die REST-API auch außerhalb der Admin-UI abrufbar (`GET /v1/importer/mappings`).
- **Profil exportieren** lädt das aktuelle Mapping zusätzlich als JSON-Datei herunter, unabhängig von einer gespeicherten Vorlage.
- **Mapping-Profil laden (Datei)** übernimmt ein zuvor exportiertes JSON-Profil direkt im Mapping-Schritt, auch bei XML-Importen.

:::note[Verfügbar ab Version 1.50.0]
Das Laden einer Profildatei ist im Mapping-Schritt möglich. Vorher war es nur im Upload-Schritt erreichbar und fehlte bei XML-Importen.
:::

:::note[Verfügbar ab Version 1.31.0]
:::

#### Cookbook: häufige Transformationen

Die Vorschau im Transformationsdialog zeigt die ersten drei Werte nach jedem gespeicherten Schritt. Immer zuerst den Probelauf ausführen.

| Aufgabe | Einstellung oder Expression | Beispiel |
|---|---|---|
| Leerzeichen entfernen | `trim` | `  Peter Müller  ` → `Peter Müller` |
| Mehrere Werte übernehmen | `split`, Trennzeichen `;` | `Rot; Blau` → zwei Werte |
| Namen umdrehen | Bei `expression` **Beispiel: „Nachname, Vorname“ umdrehen** wählen | `Müller, Peter` → `Peter Müller` |
| Präfix ergänzen | Expression `Inventar-${value}` | `42` → `Inventar-42` |
| Schreibweise vereinheitlichen | `vocab_map` | `DE` → `Deutsch` |

Expressions laufen beim Import serverseitig. Die Vorlage für Namen erwartet genau ein Komma; Werte ohne Komma bleiben unverändert.

#### Beziehungsfelder und Vokabulare aus Text auflösen

:::note[Verfügbar ab Version 1.49.0]
Texte in Spalten, die auf ein Beziehungsfeld zeigen, werden mit vorhandenen Datensätzen verknüpft.
:::

Sobald eine Spalte einem **Beziehungsfeld** zugeordnet ist, erscheint über der Mapping-Tabelle die Karte **Beziehungsfelder**. Für jedes Feld gibt es zwei Einstellungen:

- **Zuordnung**: *Über ID-Nummer* (Standard) sucht den Zieldatensatz anhand seiner ID-Nummer, zum Beispiel `vgo_occ_x_00021` für ein Werk. *Über Label* vergleicht den Text mit dem Titel des Zieldatensatzes, zum Beispiel den Namen einer Firma. Groß-/Kleinschreibung und Leerzeichen spielen keine Rolle. Passt ein Label auf mehrere Datensätze, wird die Zeile als mehrdeutig abgelehnt.
- **Wenn das Ziel fehlt**: *Zeile mit Fehler melden* (Standard) überspringt die Zeile und nennt im Probelauf den fehlenden Wert. *Ziel als Entwurf anlegen* erzeugt den Zieldatensatz mit dem Text als Titel; mehrere Zeilen mit demselben Text verwenden denselben neuen Datensatz.

Das Beziehungsfeld muss im Schema einen festen Relationstyp haben, sonst kann der Importer keine Verknüpfung anlegen. Beziehungsfelder innerhalb eines Containerfelds werden noch nicht aus Text aufgelöst.

Bei **Vokabularfeldern** wird ein Wert jetzt auch über das Label in jeder Sprache gefunden, nicht nur über den Term-Code. „Windows 2000“ trifft damit einen vorhandenen Term mit diesem Label und legt kein Duplikat an. Der Probelauf löst Vokabulare und Beziehungen genauso auf wie der Import, legt aber nichts an: Er meldet stattdessen, wie viele neue Terme und Entwürfe entstehen würden.

Die ID-Spalte steht in der Mapping-Tabelle als **→ ID-Nummer (siehe oben)**: Sie ist über die Karte *ID-Nummer* zugeordnet und wird dort geändert.

#### Mehrere Spalten in ein Feld importieren

:::note[Verfügbar ab Version 1.47.0]
Mehrere Spalten dürfen demselben **wiederholbaren** Feld zugeordnet werden, zum Beispiel `Genre1`, `Genre2` und `Genre3` einem Feld `Genre`. Die Werte werden in der Reihenfolge der Spalten zusammengeführt; leere Zellen bleiben unberücksichtigt, und ein Wert, der in derselben Zeile mehrfach vorkommt, wird nur einmal übernommen.
:::

Bei Feldern, die nicht wiederholbar sind, bleibt ein Ziel dagegen nur einer Spalte vorbehalten: Die Auswahlliste zeigt es für weitere Spalten als „(bereits zugewiesen)“ an, und eine neue Zuordnung löst die vorherige ab. Containerfelder verhalten sich wie wiederholbare Felder: Die Werte mehrerer Spalten ergeben mehrere Einträge.

Der Probelauf zählt leere Werte bei so einem Feld pro Zeile, nicht pro Spalte. Er meldet ein Feld erst dann als leer, wenn alle zugeordneten Spalten der Zeile leer sind.

#### Neue Felder beim Import anlegen

Über **+ Feld** neben einer Spalte lässt sich ein fehlendes Feld direkt anlegen; es entsteht beim Import. Wird dabei der Feldtyp **Vokabular** gewählt, legt Katalon ein gleichnamiges Vokabular an (oder nutzt ein vorhandenes mit diesem Namen) und verknüpft das Feld damit. Die Werte der Spalte werden als Begriffe angelegt; Schreibweisen, die sich nur in Groß-/Kleinschreibung oder Leerzeichen unterscheiden, gelten als derselbe Begriff.

:::note[Verfügbar ab Version 1.47.0]
Vorher entstand das Feld ohne Vokabular, und jede Zeile mit Wert wurde mit „Vokabularwert muss ein Objekt {id, label} sein“ abgelehnt. Ein auf diese Weise bereits angelegtes Feld lässt sich im Schema-Editor nachträglich mit einem Vokabular verknüpfen; danach den Import mit der Upsert-Strategie `skip` wiederholen, damit nur die fehlenden Datensätze angelegt werden.
:::

Im Dialog stehen die Feldtypen Text, Zahl, Datum, Boolean, Vokabular, Relation, URL, Rich Text, Freies Vokabular und Geo zur Auswahl. Eine Geo-Spalte erwartet Koordinaten im Format `Breite, Länge` mit Dezimalpunkt (z. B. `52.52, 13.405`). Ungültige Werte werden nicht übernommen und im Probelauf als Warnung gemeldet. Persistente Identifikatoren (PID), Normdaten und Gruppen lassen sich hier nicht anlegen: PIDs vergibt das System, Gruppen und Normdatenfelder entstehen im Schema-Editor.

:::note[Verfügbar ab Version 1.47.0]
Die Typen URL, Rich Text, Freies Vokabular und Geo.
:::

#### Orte mit Hierarchie importieren

:::note[Verfügbar ab Version 1.50.0]
Orte können eine Hierarchie bilden, zum Beispiel Land → Bundesland → Kreis → Ort.
:::

Orte haben das Feld **Übergeordneter Ort**. Jede Ebene ist ein eigener Ortsdatensatz. Beim Import von Orten bildet der Importer die Hierarchie aus einem Pfad in einer Spalte, zum Beispiel `Deutschland>Mecklenburg-Vorpommern>Schwerin>Lankower See`:

1. Ordne die Spalte dem Ziel **Titel** zu.
2. Trage darunter bei **Pfad-Trenner (optional)** das Zeichen ein, das die Ebenen trennt, hier `>`.

Das letzte Element ist der Ort, alles davor sind seine übergeordneten Orte. Leerzeichen um die Elemente werden entfernt. Fehlende Ebenen legt der Import als eigene Orte an; als ID-Nummer bekommen sie ihren Pfad. Eine Zeile ohne ID-Nummer erhält ebenfalls ihren Pfad als ID-Nummer. Steht für eine Ebene eine eigene Zeile in der Datei, wird sie verwendet und nicht doppelt angelegt. Ein leeres Element (`A>>B`) ist ein Fehler dieser Zeile. Ohne Pfad-Trenner bleibt der Wert ein einzelner Name; der Importer rät nie, ob ein Komma Ebenen trennt.

Mit dem Trenner lassen sich später alle Objekte eines Gebiets abfragen: `/v1/objects?place_id=…` findet auch Objekte, die mit einem untergeordneten Ort verknüpft sind. Löscht man einen Ort mit untergeordneten Orten, fragt Katalon, ob diese mitgelöscht oder eine Ebene nach oben gehängt werden sollen.

#### URL-Felder mit Beschriftung importieren

:::note[Verfügbar ab Version 1.52.0]
Beim Zuordnen einer Spalte oder eines XML-Elements auf ein URL-Zielfeld lässt sich eine zweite Quelle für den Anzeigetext wählen.
:::

Sobald eine Spalte oder ein XML-Selektor auf ein Feld vom Typ **URL** gemappt wird (sowohl auf oberster Ebene als auch als Unterfeld in einem Containerfeld), erscheint direkt darunter eine zusätzliche Auswahlliste:

- bei CSV-, TSV- und Excel-Dateien: **Beschriftung aus Spalte (optional)**
- bei XML-Dateien: **Beschriftung aus Selektor (optional)**

Standardmäßig steht die Auswahl auf **– keine Beschriftung –**; das URL-Feld erhält dann nur die Webadresse. Wählen Sie eine zweite Spalte bzw. einen zweiten Selektor, übernimmt Katalon die Werte als Beschriftung (`label`) zur URL:

- **Gleiche Anzahl Werte:** Wiederholte URLs und Beschriftungen werden paarweise nach ihrer Position zugeordnet.
- **Einzelne URL:** Eine einzelne URL erhält die erste Beschriftung aus der gewählten Quelle.
- **Mehrere URLs mit abweichender Anzahl Beschriftungen:** Die Beschriftungen bleiben leer, damit jede URL nur eindeutig zugeordnete Texte erhält.

Die gewählte Beschriftungsquelle zählt als aktiv genutzt und wird zusammen mit dem Mapping in **Importvorlagen** (**Vorlage speichern**) sowie in exportierten Profil-Dateien (**Profil exportieren**) gespeichert. Fehlt die gespeicherte Beschriftungsquelle in einer späteren Importdatei, meldet Katalon sie beim Laden der Vorlage als fehlenden Selektor und übernimmt die URLs ohne Beschriftung.

Im LIDO-Export liefert ein URL-Feld die Webadresse als `lido:conceptID` und die Beschriftung als `lido:term` (ohne Beschriftung steht die URL in beiden Elementen); siehe [URL-Felder mit Beschriftung](/katalon-docs/integration/export-mappings/#url-felder-mit-beschriftung).

#### Containerfelder importieren

Containerfelder bestehen aus wiederholbaren Einträgen mit Subfeldern. Im Mapping-Dropdown stehen sie als `Container → Subfeld`, zum Beispiel `Person → Vorname` und `Person → Nachname`.

Ordne die Quellspalten den einzelnen Subfeldern zu. Pro Importzeile wird eine Containerinstanz angelegt:

| CSV-Spalte | Katalon-Feld | Ergebnis |
|---|---|---|
| `vorname` | `Person → Vorname` | `{"person": [{"vorname": "Peter"}]}` |
| `nachname` | `Person → Nachname` | `{"person": [{"vorname": "Peter", "nachname": "Müller"}]}` |

Pflicht-Subfelder prüft der Probelauf wie andere Pflichtfelder. Eine einzelne Quellspalte kann derzeit nicht gleichzeitig auf mehrere Subfelder gemappt werden; dafür die Daten vorher in getrennte Spalten aufteilen.

Wiederholte XML-Subfelder werden positionsweise zu mehreren Containerinstanzen zusammengeführt. Haben die beteiligten XML-Elemente unterschiedlich viele Werte, stoppt der Probelauf mit einem Fehler statt Werte falsch zu kombinieren.

#### Auto-Mapping

Nach dem Upload versucht der Importer, Spalten automatisch zuzuordnen, nach folgender Priorität:

1. **Exakt:** Der Spaltenname (nach Normalisierung auf Kleinbuchstaben und Unterstriche) entspricht exakt dem internen Feldnamen, oder exakt dem deutschen Label eines Feldes (Groß-/Kleinschreibung ignoriert).
2. **Synonym:** Der Spaltenname steht in einer festen Synonymliste für gängige Feldnamen (z. B. `titel`, `objektbezeichnung` → `title`; `autor`, `urheber`, `künstler` → `creator`; `datum`, `jahr`, `datierung` → `date`).
3. **Fuzzy:** Bleibt kein exakter oder Synonym-Treffer, sucht der Importer per Levenshtein-Distanz das ähnlichste Feld (internen Namen oder DE-Label).

Beispiele für automatisches Matching:

| CSV-Spalte | Matched auf Feld | Über |
|---|---|---|
| `title` | Feld mit `name = "title"` | exakt |
| `Titel` | Feld mit `label.de = "Titel"` | exakt |
| `date-created` | Feld mit `name = "date_created"` (Bindestrich → Unterstrich) | exakt |
| `Autor` | Feld mit `name = "creator"` | Synonym |
| `Titl` (Tippfehler) | Feld mit `name = "title"` | Fuzzy |

Das Auto-Mapping ist ein Vorschlag und kann manuell korrigiert werden.

#### Medienzuordnung bei Objekten

Beim Ziel-Typ **Objekte** kann zusätzlich eine Spalte oder ein XML-Element mit Bilddateinamen gewählt werden. Diese Medienzuordnung ist optional und kein Metadatenfeld. Wiederholte XML-Elemente dürfen mehrere Dateinamen für dasselbe Objekt enthalten.

Erkennt der Importer einen passenden Selector wie `resourceID`, zeigt er einen Vorschlag. Die Zuordnung wird erst übernommen, wenn **verwenden** angeklickt oder der Selector im Auswahlfeld gewählt wurde.

Die Bilddateien werden noch nicht hochgeladen. Der Metadatenimport speichert zunächst nur die Zuordnung zwischen Objekt und Dateiname. Sie wird im späteren Batch-Medienimport verwendet.

### Schritt 3: Probelauf (Dry Run)

Der Probelauf prüft die gemappten Daten, ohne etwas zu speichern.

**Was wird geprüft:**

| Prüfung | Ergebnis bei Fehler |
|---|---|
| Pflichtfelder gemappt | Hinweis (Warning) — nicht zwingend ein Fehler pro Zeile |
| Pflichtfeld in gemappter Spalte ist leer | Fehler für die betroffene Zeile |
| Zeile hat nach Mapping keine Felder | Fehler — Zeile wird übersprungen |
| Gewählter Medien-Selector fehlt | Fehler für den Import |
| Ein Dateiname gehört zu mehreren Datensätzen | Fehler für die betroffenen Zeilen |

**Ausgabe des Probelaufs:**

- **Zeilen gesamt**: Gesamtanzahl Datenzeilen in der Datei
- **Gültig**: Anzahl Zeilen ohne Fehler
- **Fehler**: Anzahl Zeilen mit Fehlern, mit Detailtabelle (Zeilennummer + Fehlermeldung)
- **Hinweise**: Warnungen, die nicht zwingend einen Import-Fehler bedeuten (z.B. nicht gemappte Pflichtfelder)
- **Vorschau**: Die ersten fünf Datensätze in gemappter Form
- **Medienzuordnung**: Anzahl der Datensätze mit Medien, erkannte Dateinamen, Datensätze ohne Dateinamen und Konflikte

Zeilen mit Fehlern werden beim echten Import übersprungen. Nur gültige Zeilen werden importiert.

Der Import-Button ist nur aktiv, wenn mindestens eine gültige Zeile vorhanden ist.

### Schritt 4: Import

Der Import startet einen Hintergrundprozess (Celery-Task). Die Admin-UI zeigt den laufenden Status an und aktualisiert sich automatisch (Polling alle 1,5 Sekunden).

Mögliche Zustände:
- **Läuft…** — Task ist in der Queue oder in Bearbeitung
- **Abgeschlossen** — zeigt Anzahl angelegter Datensätze und eventuelle Fehler
- **Fehlgeschlagen** — zeigt die Fehlermeldung des Tasks

Nach Abschluss erhält die Person, die den Import gestartet hat, zusätzlich eine E-Mail mit den zusammengefassten Ergebnissen, sofern der Betreiber den E-Mail-Versand eingerichtet hat.

Je nach Import-Option kann der Lauf neue Datensätze nachträglich veröffentlichen.

Wenn eine Medienzuordnung gewählt wurde, speichert der Task die erkannten Dateinamen für neu angelegte und aktualisierte Objekte. Bei der Upsert-Strategie `skip` bleiben die vorhandenen Metadaten unverändert; die Medienzuordnungen werden trotzdem am bestehenden Objekt ergänzt. Das Ergebnis nennt die Anzahl der neu gespeicherten Medienreferenzen.

Nach dem Import: **Neuer Import** setzt den Wizard zurück.

### Bilder anschließend hochladen

Nach einem Metadatenimport mit Medienzuordnung führt **Medien hochladen** direkt zum Batch-Medienimport. Alternativ kann der Tab **Medien** geöffnet werden.

1. Einen Bildordner oder ein ZIP-Archiv auswählen.
2. Den Batch-Import starten.
3. Katalon vergleicht die Dateinamen mit den gespeicherten Medienreferenzen und legt die Bilder an den passenden Objekten ab.

Groß-/Kleinschreibung und die Unicode-Schreibweise werden beim Vergleich normalisiert. Ordnerbestandteile aus der Quelldatei werden nicht für den Vergleich verwendet. Ein Dateiname muss innerhalb des Imports eindeutig einem Objekt zugeordnet sein. Mehrdeutige oder doppelt hochgeladene Dateinamen werden gemeldet und nicht automatisch verknüpft.

Eine CSV- oder TSV-Datei bleibt als manueller Fallback verfügbar. Sie verwendet die Spalten `filename` oder `dateiname`, `object_id` oder `objekt_id` und optional `media_type` oder `medientyp`. Explizite CSV-Zuordnungen haben Vorrang; nicht in der CSV genannte Dateien können weiterhin über gespeicherte Referenzen oder die bisherige UUID-Konvention zugeordnet werden.

Eine fehlerhafte Mapping-Datei stoppt den Lauf: Es werden keine Bilder importiert, und Katalon wechselt nicht automatisch zur Zuordnung über gespeicherte Referenzen oder UUIDs. Die gemeldeten Mapping-Fehler müssen zuerst korrigiert werden.

---

## Was wird importiert

Neue Datensätze werden standardmäßig mit **Status `draft`** (Entwurf) angelegt. Sie sind im Public-Portal nicht sichtbar und können nach der Überprüfung manuell veröffentlicht werden oder per `auto_publish` direkt nach dem Import live gehen.

Jeder Feldwert wird als einfacher Textwert gespeichert:
```json
{"title": [{"value": "Straße in Marrakesch"}]}
```

Mit `vocab_map` und anderen Transformationsschritten lassen sich Werte vor dem Import normalisieren.

---

## Spaltenmapping — technische Details

Das Mapping ist eine JSON-Struktur der Form:

```json
{
  "Spaltenname in CSV": "interner_feldname",
  "Titel": "title",
  "Datum": "date_created"
}
```

Spalten, die auf den leeren String gemappt sind oder nicht im Mapping erscheinen, werden ignoriert.

---

## Einschränkungen

| Einschränkung | Details |
|---|---|
| Unterstützte Metadatenformate | CSV, TSV, Excel (.xlsx), XML, MARC 21, PICA+ und allegro-C. |
| Max. 500 MB je Upload-Anfrage | Betreiber-Konfiguration `importer_max_upload_size_mb`, Default 500 MB. Bei mehreren XML-Dateien darf ihre Gesamtgröße das Limit nicht überschreiten. |
| Bilddateien in separatem Schritt | Die Zuordnung kann im Metadatenimport vorbereitet werden; die Dateien werden danach im Medien-Tab hochgeladen. |
| Bestehende Datensätze | `skip`, `merge` und `replace` werden unterstützt. Bei `skip` können Medienreferenzen ergänzt werden, ohne Metadaten zu ändern. |
| Status immer `draft` | Neue Datensätze starten standardmäßig als `draft`, können aber per `auto_publish` veröffentlicht werden. |
| Relationsfelder | Texte werden über ID-Nummer oder Label mit vorhandenen Datensätzen verknüpft, fehlende Ziele können als Entwurf angelegt werden (siehe „Beziehungsfelder und Vokabulare aus Text auflösen“). Nicht unterstützt: Beziehungsfelder in Containerfeldern und Felder ohne festen Relationstyp. |
