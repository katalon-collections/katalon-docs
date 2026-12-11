---
title: "Katalon – Schema-Verwaltung"
---

## Übersicht

Das Schema bestimmt, welche Felder ein Datensatz eines bestimmten Primärtyps hat. Die Verwaltung erfolgt in der Admin-UI unter **Konfiguration → Schemata**. Felder können ohne Datenbankmigrationen angelegt, bearbeitet und gelöscht werden.

Für eine durchgehende Beispielkonfiguration mit Relationsfeldern und einem anschließenden Vorgang siehe [Walkthrough: eine eigene Sammlung einrichten](/katalon-docs/getting-started/eigene-sammlung). Weitere wiederverwendbare Konfigurationen stehen im [Cookbook](/katalon-docs/administration/cookbook).

Nur Benutzer mit der Rolle `admin` oder `superuser` können Felder anlegen, ändern oder löschen.

---

## Felder anlegen (Admin-UI)

1. Admin-UI öffnen, im linken Menü **Schemata** wählen.
2. Links den Primärtyp auswählen (Objekte, Entitäten, Orte, Occurrences).
3. Rechts oben **Neues Feld** klicken.
4. Im Formular die Feldeigenschaften ausfüllen und speichern.

Nach dem Speichern ist das Feld sofort in allen Erfassungsformularen sichtbar. Bestehende Datensätze bleiben gespeichert. Ist das Feld ein Pflichtfeld, markiert Katalon die betroffenen Datensätze als „Schema unvollständig“ (siehe Abschnitt „Schema unvollständig“).

### Felder löschen und Altdaten (Legacy-Felder)

Das Löschen eines Feldes ist ein Soft-Delete: Das Feld wird als `is_deleted` markiert und aus der Schema-Konfiguration sowie neuen Eingabeformularen entfernt. Bereits gespeicherte Feldwerte in bestehenden Datensätzen bleiben in der Datenbank unberührt erhalten.

:::note[Verfügbar ab Version 1.34.0]
Wird ein bestehender Datensatz geöffnet, der noch Werte eines inzwischen entfernten Feldes enthält, zeigt das Erfassungsformular diese Werte in einem gesonderten Bereich als **„Nicht im Schema“** (Legacy-Felder) an:

- Die gespeicherten Werte bleiben vollständig lesbar und gehen beim Speichern des Datensatzes nicht verloren.
- Katalogisierende können nicht mehr benötigte Altdaten über **„Wert entfernen“** gezielt bereinigen.
- Das Vorhandensein solcher Altdaten blockiert das Speichern des restlichen Datensatzes nicht.
:::

### Felder wiederherstellen

Gelöschte Felder lassen sich über die Feldliste mit **„Wiederherstellen“** reaktivieren.
Katalon prüft dabei serverseitig, ob das noch möglich ist:

- Ist das Feld ein Subfeld einer Feldgruppe, muss die übergeordnete Gruppe aktiv sein —
  gelöschte Eltern-Gruppen müssen zuerst selbst wiederhergestellt werden.
- Interner Feldname und ggf. konfigurierte Detailrolle dürfen nicht mit einem
  inzwischen neu angelegten aktiven Feld kollidieren; in dem Fall meldet Katalon einen
  Fehler statt eines stillen Konflikts.
- Wird eine Feldgruppe wiederhergestellt, werden ihre gelöschten Subfelder automatisch
  mit reaktiviert. Einzelne Subfelder lassen sich zusätzlich separat über den
  Wiederherstellen-Button in der Detailansicht der Gruppe zurückholen.

:::note[Verfügbar ab Version 1.37.0]
Kollisions- und Eltern-Prüfung beim Wiederherstellen sowie das kaskadierende
Wiederherstellen von Subfeldern einer Feldgruppe.
:::

Direkt unter dem Label lässt sich ein mehrsprachiger **Hilfetext** hinterlegen. Er erscheint im Erfassungsformular als kleines Hinweis-Icon (?) neben dem Feldlabel und zeigt beim Klick Ausfüllhinweise, Konventionen oder Beispiele für dieses Feld an — hilfreich etwa für Datumsformate, Kontrollierte-Vokabular-Konventionen oder interne Abkürzungen, die nicht aus dem Feldlabel allein hervorgehen.

:::note[Verfügbar ab Version 1.30.0]
:::

---

## Eigenschaften einer Felddefinition

Im Feldformular bleiben die Grundoptionen **Pflichtfeld**, **Wiederholbar** und – soweit möglich – **Mehrsprachig** direkt sichtbar. Feldtyp-spezifische Einstellungen wie Vokabular, Relation oder Normdaten-Quelle erscheinen ebenfalls direkt am Feld. Sortierung, Portal- und Suchdarstellung, öffentliche API-Ausgabe, Facetten, Validierung, Standardwert, Sperre und KI-Konfiguration liegen unter **Erweiterte Optionen**.

| Eigenschaft | Pflicht | Beschreibung |
|---|---|---|
| `name` | Ja | Interner Bezeichner (Kleinbuchstaben, Unterstriche). Unveränderlich nach dem Anlegen. Beispiel: `photographer` |
| `label.de` | Empfohlen | Deutsches Anzeigelabel. Erscheint in der UI. |
| `label.en` | Optional | Englisches Anzeigelabel. |
| `help_text.de` / `help_text.en` | Optional | Hilfetext, der Katalogisierenden im Erfassungsformular neben dem Feldlabel als Hinweis-Icon angezeigt wird (z. B. Ausfüllhinweise oder Konventionen für das Feld). |
| `field_type` | Ja | Feldtyp (siehe unten). |
| `is_required` | Nein | Wenn gesetzt, muss das Feld beim Speichern eines Datensatzes befüllt sein. |
| `is_repeatable` | Nein | Wenn gesetzt, können mehrere Werte pro Datensatz gespeichert werden. |
| `sort_order` | Nein | Numerische Sortierreihenfolge im Formular. Kleinere Zahlen erscheinen zuerst. |
| `target_subtype` | Nein | Wenn gesetzt, gilt das Feld nur für den angegebenen Subtyp. |
| `is_public` | Nein | Standardmäßig aktiv. Ist die Option **„Öffentlich über APIs ausgeben“** deaktiviert, bleibt der Wert für angemeldete Mitarbeitende sichtbar, wird aber weder im Public-Portal noch über anonyme REST-, Such-, OAI- oder IIIF-Ausgaben veröffentlicht. |
| `detail_slot` | Nein | Ordnet das Feld auf öffentlichen Detailseiten dem Hauptbereich oder der Seitenspalte zu. Standard: Seitenspalte. |
| `detail_role` | Nein | Kann das Feld als Beschreibung auszeichnen. Pro Datensatztyp und Subtyp ist nur ein Beschreibungsfeld zulässig. |
| `settings` | Nein | Feldtyp-spezifische Optionen als JSON-Objekt (siehe unten). |

## Öffentliche und interne Felder

Die Sichtbarkeit eines Feldes in einer Detail- oder Listenansicht ist keine Zugriffskontrolle. Für Daten wie interne Notizen, Kontaktdaten oder noch nicht veröffentlichte Provenienzangaben muss zusätzlich **„Öffentlich über APIs ausgeben“** deaktiviert werden.

Dann wird der gespeicherte Wert nicht gelöscht und bleibt in der Admin-UI sowie in authentifizierten API-Antworten verfügbar. Katalon entfernt ihn aber serverseitig aus allen anonymen Ausgabewegen: Public-Portal, öffentliche REST-Antworten, Suchindex und Facetten, OAI-PMH sowie IIIF-Manifeste. Das gilt auch für einzelne Sub-Felder einer Gruppe.

:::note[Verfügbar ab Version 1.50.0]
Für Dateien am Feldtyp **Datei** gilt dieselbe Regel über das Feld: Dateien eines öffentlichen Feldes sind im Portal abrufbar, Dateien eines nicht öffentlichen Feldes nicht. Eine einzelne Datei lässt sich nicht gesondert sperren. Für interne Dateien neben öffentlichen legen Sie deshalb ein zweites, nicht öffentliches Feld an. Details: [Feldtyp Datei](#file--datei).
:::

:::note[Verfügbar ab Version 1.26.0]
Das (De-)Aktivieren von **„Öffentlich über APIs ausgeben“** ändert den Inhalt des Suchindex und löst automatisch einen Neuaufbau im Hintergrund aus. Bei größeren Beständen (mehrere zehntausend Datensätze) kann es einige Minuten dauern, bis die Änderung vollständig im Portal wirksam ist. Das reine Ein- oder Ausschalten einer **Facette** (in den Admin-Einstellungen unter Facetten) benötigt dagegen keinen Neuaufbau und wirkt sofort — siehe [Suche im Portal](../../integration/portal-suche).
:::

## Felder auf Portal-Detailseiten anordnen

Im Feldformular legt **Detailseiten-Bereich** fest, ob ein öffentliches Feld im Hauptbereich oder in der Seitenspalte erscheint. Mit **Detailseiten-Rolle: Beschreibung** wird ein Feld als zentraler Beschreibungstext verwendet. Pro Datensatztyp und Subtyp kann nur ein Feld diese Rolle haben.

Die Position der gesamten Seitenspalte wird nicht pro Feld eingestellt, sondern unter **Einstellungen → Portal** global auf links oder rechts gesetzt. Felder, die nicht öffentlich ausgegeben werden, erscheinen unabhängig von diesen Layout-Einstellungen nicht im Portal.

## Systemfelder: `idno` und `label`

Jeder Datensatz der sieben Haupttypen (Objekte, Entitäten, Orte, Occurrences, Vorgänge, Sammlungen, Lagerorte) hat neben den frei konfigurierbaren Feldern zwei feste Systemfelder: `idno` (ID-Nr.) und `label` (Titel). Im Schema-Editor stehen sie mit dem Vermerk **System** immer ganz oben in der Feldliste und lassen sich nicht löschen oder umsortieren. Im Erfassungsformular erscheinen sie als eigene Eingaben im Bereich **Stammdaten**, nicht in der frei sortierbaren Metadaten-Sektion darunter. Anpassbar bleibt bei beiden nur der mehrsprachige Anzeigename (Label DE/EN) und der Hilfetext — Feldtyp, Pflicht, Wiederholbarkeit und die übrigen Struktureinstellungen sind fest vorgegeben.

**`idno`** ist die fachliche/institutionelle Kennung des Datensatzes (Inventarnummer, Signatur, Standortnummer o. Ä.) zusätzlich zur internen, für Nutzer:innen nicht sichtbaren Datensatz-ID. Sie ist beim Speichern eines öffentlichen oder internen Datensatzes ein Pflichtfeld. Wer die manuelle Eingabe vermeiden will, hinterlegt unter **Einstellungen → ID-Schemas** ein automatisches Nummernschema für den jeweiligen Haupttyp — dann wird `idno` beim Anlegen automatisch vergeben (siehe z. B. [Lagerorte](/katalon-docs/administration/lagerorte) für ein Beispiel dieser Konfiguration).

**`label`** ist der Titel bzw. die Bezeichnung des Datensatzes und ebenfalls Pflicht. Existiert für ein Objekt kein sinnvoller eigener Titel — etwa eine unbenannte Gebrauchsgrafik oder eine naturwissenschaftliche Probe ohne Titel —, vergibt das Fachpersonal selbst einen kurzen Ersatztitel in eckigen Klammern, z. B. `[Ohne Titel]` oder beschreibender `[Basaltprobe, Fundort X]`. Diese Klammer-Konvention orientiert sich an gängigen Katalogisierungsstandards (RDA "devised title", ISAD(G) "supplied title") und markiert den Titel als von der katalogisierenden Person ergänzt statt vom Objekt selbst übernommen. Katalon vergibt einen solchen Ersatztitel nicht automatisch.

:::note[Verfügbar ab Version 1.34.0]
:::

---

## Alle Feldtypen

### `text` – Einzeiliger Freitext

Für kurze Texte ohne Formatierung. Kann mit einem Regex validiert werden.

Beispiele:
- Titel
- Inventarnummer (als zusätzliche Kennung neben `idno`)
- ISBN, ISSN, DOI
- Herstellerbezeichnung

**Settings:**

| Schlüssel | Typ | Beschreibung |
|---|---|---|
| `validation_regex` | String | Optionaler regulärer Ausdruck. Eingabe wird beim Speichern gegen diesen Ausdruck geprüft. |

Beispiel:
```json
{"validation_regex": "^97[89]-[0-9]{10}$"}
```

---

### `richtext` – Mehrzeiliger formatierbarer Text

Für längere Beschreibungen mit einfacher Formatierung (Überschriften, Fett, Kursiv, Listen, Links).

:::note[Verfügbar ab Version 1.44.0]
Die Eingabe erfolgt im WYSIWYG-Editor; gespeichert wird sauberes Markdown. In XML-Exporten (LIDO, METS/MODS, `oai_dc`) wird Markdown automatisch in Fließtext ohne Auszeichnungszeichen umgewandelt.
:::

Beispiele:
- Beschreibungstext
- Provenienzangaben
- Restaurierungsnotizen

---

### `date` – Datum

Akzeptiert Jahres-, Jahres-Monats- und Tagesangaben sowie Unschärfe, Zeiträume und offene Intervalle. Eingabe im Erfassungsformular, Anzeige in der Admin-UI und im Portal verwenden dieselbe Schreibweise.

:::note[Verfügbar ab Version 1.52.0]
Eingabe und Anzeige von Datumsangaben in der Admin-UI wie im Portal, einschließlich „43 v. Chr.“, „ca. 1900“, „vor 1800“, „nach 1800“, „1900 (unsicher)“ und Zeiträumen.
:::

| Eingabe | Gespeicherter Wert | Anzeige |
|---|---|---|
| `1923`, `1923-05`, `1923-05-14` | `1923`, `1923-05`, `1923-05-14` | unverändert |
| `43 v. Chr.` oder `-43` | `-0042` | `43 v. Chr.` |
| `ca. 1900` | `1900~` | `ca. 1900` |
| `1900 (unsicher)` | `1900?` | `1900 (unsicher)` |
| `ca. 1900 (unsicher)` | `1900~?` | `ca. 1900 (unsicher)` |
| `vor 1800` | `/1800` | `vor 1800` |
| `nach 1800` | `1800/` | `nach 1800` |
| `1800 bis 1900` | `1800/1900` | `1800–1900` |

**Jahre vor Christus**: Geben Sie `43 v. Chr.` oder `-43` ein, Katalon speichert `-0042`. Gespeichert werden Jahre nach der ISO-8601-Zählung mit Jahr 0: 1 v. Chr. = `0000`, 43 v. Chr. = `-0042`, 44 v. Chr. = `-0043`. API, Import und Export verwenden diese Werte. Der Kalender-Button im Formular steht nur für einfache Datumsangaben ohne v. Chr., Unschärfe oder Zeitraum zur Verfügung.

#### Eingabeformate und Anzeigeformat

:::note[Verfügbar ab Version 1.54.0]
:::

Im Erfassungsformular können Sie Tagesdaten in den gängigen Schreibweisen eingeben: `26.11.1980`, `26/11/1980`, `26-11-1980`, `1980-11-26`, `1980/11/26` oder `1980.11.26`. Monatsangaben gehen als `11.1980` oder `11/1980`. Tag und Monat stehen bei Schrägstrich und Bindestrich wie im Deutschen vorn. Zeiträume trennen Sie mit `bis`, `–` oder ` - ` mit Leerzeichen, etwa `1.6.1980 - 26.6.1980`. Zweistellige Jahre werden abgelehnt, weil das Jahrhundert offen bliebe.

Wie ein Datum angezeigt wird, legen Sie im Schema-Editor unter **Anzeigeformat** fest. Ohne Angabe erscheint es in ISO-Form (`1980-11-26`). Sie können eine Vorlage wählen oder das Muster über die anklickbaren Bausteine und Trennzeichen im Editor zusammenklicken — direktes Tippen und Bearbeiten im Eingabefeld funktioniert ebenfalls:

| Platzhalter | Bedeutung | Beispiel für den 26.06.1980 |
|---|---|---|
| `d` / `dd` | Tag | `26` / `26` |
| `M` / `MM` | Monat als Zahl | `6` / `06` |
| `MMM` / `MMMM` | Monatsname kurz / lang | `Juni` / `Juni` (Englisch `Jun` / `June`) |
| `y` / `yy` / `yyyy` | Jahr | `1980` / `80` / `1980` |
| `EEE` / `EEEE` | Wochentag kurz / lang | `Do.` / `Donnerstag` |
| `'Text'` | wörtlicher Text | `'am'` ergibt `am` |

`EEEE, d. MMMM yyyy` ergibt zum Beispiel „Donnerstag, 26. Juni 1980“. Für jede Sprache gibt es ein eigenes Muster, für Englisch etwa `EEEE, MMMM d, yyyy` („Thursday, June 26, 1980“). Monats- und Wochentagsnamen folgen der Anzeigesprache. Eine Sprache ohne eigenes Muster übernimmt das erste gesetzte, mit übersetzten Namen. Bei Monats- und Jahresangaben entfallen die fehlenden Teile samt Trennzeichen: Dasselbe Muster zeigt `1980-06` als „Juni 1980“ und `1980` als „1980“. Zusätze wie „ca.“, „(unsicher)“, „v. Chr.“ und Zeiträume bleiben erhalten. Das Format gilt im Portal, in der Admin-Liste und als Vorschau unter dem Eingabefeld. Gespeichert wird weiterhin ISO, ebenso in API, Import und Export.

Beispiele für Felder:
- Entstehungsdatum
- Erwerbsdatum
- Ausstellungsdatum

---

### `number` – Numerischer Wert

Für ganzzahlige oder Dezimalzahlen.

Beispiele:
- Höhe in Millimetern
- Gewicht in Gramm
- Auflage (Anzahl)
- Seitenzahl

---

### `boolean` – Ja/Nein

Für binäre Eigenschaften.

Beispiele:
- Ist digitalisiert?
- Ist restauriert?
- Enthält Personendaten?

---

### `vocab` – Vokabularfeld

Ermöglicht die Auswahl eines Terms aus einem kontrollierten Vokabular. Das zugehörige Vokabular wird in `settings.vocabulary_id` referenziert.

**Settings:**

| Schlüssel | Typ | Beschreibung |
|---|---|---|
| `vocabulary_id` | UUID | ID des Vokabulars aus der Vokabular-Verwaltung. Pflicht für `vocab`-Felder. |

Beispiel:
```json
{"vocabulary_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"}
```

Die UUID des Vokabulars findet man in der Admin-UI unter **Konfiguration → Vokabulare**.

:::note[Verfügbar ab Version 1.25.2]
Hierarchie-Browser: Bei hierarchischen Vokabularen (Broader/Narrower) lässt sich
neben der Textsuche der Baum direkt im Feld durchklicken. Der Baum-Button rechts
neben dem Eingabefeld öffnet die Strukturansicht, über die Tabs „Suche“ und
„Struktur“ wechselt man zwischen beiden Modi. Die Pfeile vor einem Begriff
klappen die jeweils tiefere Ebene auf oder zu; ein Klick auf den Begriff selbst
übernimmt ihn in das Feld. Der ausgewählte Term zeigt weiterhin seinen
übergeordneten Pfad (Broader-Kette) als Breadcrumb an.
:::

Beispiele für Felder:
- Materialart (Vokabular: Materialien)
- Kameratyp (Vokabular: Kameratypen)
- Genre (Vokabular: Genres)


:::tip[Best Practice: Lizenz- und Rechtefelder]
Lizenz- und Rechteangaben (z. B. Creative Commons, RightsStatements.org) sollten **niemals als Freitextfeld** (`text`), sondern stets als kontrolliertes Vokabularfeld (`vocab`) mit hinterlegter kanonischer URI angelegt werden, um Anforderungen an maschinenlesbare Metadaten (z. B. ECHOES D6.2, Europeana, DDB) zu erfüllen.
👉 Siehe das Rezept im [Cookbook: Maschinenlesbare Lizenzen und Rechteangaben](/katalon-docs/administration/cookbook#maschinenlesbare-lizenzen-und-rechteangaben-echoes--fair).
:::
---

### `vocab_free` – Vokabularfeld mit Freitext

Texteingabe mit optionalem Vokabular als Autocomplete-Quelle. Im Gegensatz zu `vocab` ist der eingegebene Wert nicht an einen Term im Vokabular gebunden — der User kann beliebige Texte eintragen oder einen Vorschlag aus der Autocomplete-Liste wählen.

**UX-Unterschied zu `vocab`:**

| | `vocab` | `vocab_free` |
|---|---|---|
| Eingabe | Strikter Picker, nur Vokabular-Terms wählbar | Freitextfeld mit optionalen Vorschlägen |
| Gespeichertes Format | `{"id": "uuid", "label": "Begriff"}` | `"Begriff"` (plain string) |
| Referenz-Integrität | Term-ID bleibt verknüpft | Kein referenzieller Bezug |

**Settings:**

| Schlüssel | Typ | Beschreibung |
|---|---|---|
| `vocabulary_id` | UUID | Optional. Vokabular, dessen Terms als Autocomplete-Vorschläge angezeigt werden. Ohne Angabe: reines Freitextfeld ohne Vorschläge. |

:::note[Verfügbar ab Version 1.25.2]
Ist ein hierarchisches Vokabular hinterlegt, steht auch hier der Hierarchie-Browser
zur Verfügung (Baum-Button rechts neben dem Eingabefeld): Begriffe lassen sich
durch die Struktur klicken statt sie zu suchen, freie Eingabe bleibt weiterhin möglich.
:::

Beispiel:
```json
{"vocabulary_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"}
```

Beispiele für Felder:
- Technik / Herstellungsverfahren (viele Freitextvarianten, Vokabular als Hilfe)
- Schlagwort (freie Eingabe, aber Kontrolle über bekannte Begriffe)

---

### `relation` – Verknüpfung zu einem anderen Datensatz

Verknüpft den Datensatz mit einem anderen Datensatz (Object, Entity, Place oder Occurrence). Die Relation wird in der `relations`-Tabelle gespeichert.

Beispiele:
- Fotograf:in → Entity (Person)
- Aufnahmeort → Place
- Vorlage → Object (ein anderes Objekt)
- Exemplar von → Occurrence (ein bibliografisches Werk)

Relationsfelder sind für fachlich benannte Beziehungen im Erfassungsformular
bestimmt, etwa „Autor:in“ oder „Aufnahmeort“. Sie können einen Zieltyp, ein
Relationstyp-Vokabular und optional einen festen Relationstyp festlegen. Ohne
festen Typ kann die Person, die katalogisiert, einen passenden Typ aus dem
Vokabular wählen. Mit festem Typ wird genau diese Semantik verwendet.


:::note[Verfügbar ab Version 1.49.0]
Wird ein Relationsfeld bearbeitet, obwohl dieselbe Beziehung bereits in Gegenrichtung als Feld existiert (zum Beispiel „zugehöriges Werk“ an der Expression und „Expression“ am Werk), zeigt der Schema-Editor einen Hinweis. Speichern bleibt möglich. Verknüpfungen erscheinen am Zieldatensatz automatisch als eingehende Beziehung mit dem Gegenlabel des Relationstyps; ein zusätzliches Feld muss getrennt gepflegt werden und kann abweichen.
:::

Die Beziehungen-Karte eines gespeicherten Datensatzes ist keine zweite
Bearbeitungsoberfläche für solche Felder: Sie zeigt den vollständigen
Beziehungsgraphen und fügt nur weitere, freie Beziehungen zu anderen
Haupttypen hinzu. So bleibt eine fachlich konfigurierte Beziehung im zugehörigen
Formularfeld bearbeitbar, während zusätzliche Graph-Beziehungen weiterhin
möglich sind.

Für die Portalsuche kann ein Relationsfeld ausgewählte Felder seines Zieltyps
(`inherited_fields`, Option **Felder des Zieldatensatzes mit anzeigen**) in den
Suchindex übernehmen und auf der Detailseite direkt unter dem verknüpften
Eintrag einblenden. Ein fester Relationstyp beschränkt diese Werte im Index auf
die entsprechende Beziehung; ohne festen Typ werden Werte aller Beziehungen
zum gewählten Zieltyp übernommen.

:::note[Verfügbar ab Version 1.46.0]
Zeigt ein Relationsfeld auf den Zieltyp **Ort (`place`)**, kann zusätzlich die Option **Karte des verknüpften Ortes auf der Detailseite anzeigen** (`show_place_map`) aktiviert werden. Besitzt der verknüpfte Ort Stammkoordinaten (`lat`/`lon`), blendet das Portal direkt unter dem Beziehungsfeld eine interaktive Karte ein; bei fiktiven Orten oder Orten ohne Koordinaten entfällt die Karte automatisch.
:::

---

### `geo` – Geografische Koordinaten

Speichert einen geografischen Punkt (`lat`, `lon`) und optional einen Unschärferadius in Metern (`accuracy_m`, z. B. für ungefähre Fundorte). Für Datensätze vom Typ Ort (`place`) werden die Stammkoordinaten außerdem als PostGIS-Geometrie gespeichert.

:::note[Verfügbar ab Version 1.44.0]
Im Erfassungsformular (sowohl in `geo`-Schemafeldern als auch ab Version 1.46.0 in den Stammkoordinaten von Orten) lässt sich eine interaktive Karte mit Ortssuche (OpenStreetMap Nominatim) aufklappen: Ein Klick in die Karte oder auf einen Suchtreffer übernimmt Breiten- und Längengrad. Im Portal wird der Punkt auf einer Karte dargestellt, bei gesetztem `accuracy_m` inklusive Unschärfekreis. `geo` kann auch als Subfeld innerhalb einer Feldgruppe (`group`) verwendet werden.
:::

Beispiel für den gespeicherten Wert:
```json
{"lat": 52.520008, "lon": 13.404954, "accuracy_m": 250}
```

Beispiele:
- Exakter Aufnahmestandort einer Fotografie
- Ungefährer Fundort eines Objekts mit Unschärferadius

---

### `url` – Weblink

Speichert einen externen Link mit einem optionalen Linktitel. Die URL wird beim
Speichern geprüft und in Admin-UI und Portal klickbar dargestellt.

Beispiele:
- Digitalisat in einem externen Repositorium
- Projekt- oder Ausstellungsseite
- Bereits vergebener externer Identifier mit Zielseite

Ein Wert besteht aus URL und optionalem Titel:

```json
{"value": "https://example.org/digitalisat/42", "label": "Digitalisat"}
```

---

### `pid` – Persistenter Identifier

Für einen von Katalon vergebenen persistenten Identifier. PID-Felder sind im
Erfassungsformular schreibgeschützt: Mitarbeitende wählen **Reservieren**, um
einen Identifier zu vergeben; danach wird er als Resolver-Link angezeigt.
Beim Veröffentlichen reserviert Katalon fehlende, konfigurierte PIDs automatisch.
Schlägt die Vergabe fehl, wird die Veröffentlichung abgebrochen.

**Settings:**

| Schlüssel | Typ | Beschreibung |
|---|---|---|
| `pid_provider` | String | `ark` oder `dnb_urn`. Legt den Vergabedienst fest. Nur vollständig konfigurierte Dienste sind auswählbar. |

Beispiel:
```json
{"pid_provider": "ark"}
```

Beispiele:
- ARK für einen öffentlichen Datensatz
- DNB-URN für einen veröffentlichten Datensatz

Ist kein Dienst betriebsbereit, steht der Feldtyp `pid` bei neuen Feldern nicht
zur Auswahl. Bereits vergebene PIDs bleiben sichtbar, auch wenn ihr Dienst
später abgeschaltet wird.


### `authority` – Normdatenfeld

Für normierte Entitäten und Identifier aus angebundenen externen Quellen (GND, Wikidata, GeoNames, VIAF, Getty AAT, Getty TGN, ICONCLASS).

Im Erfassungsformular bietet das Feld eine interaktive Autocomplete-Suche gegen die externe API in Echtzeit. Bei Auswahl werden Identifier, Label, Beschreibung und ggf. Geokoordinaten (GeoNames) gespeichert und als klickbare Verlinkung zur Originalquelle dargestellt.

**Settings:**

| Schlüssel | Typ | Beschreibung |
|---|---|---|
| `source` | String | ID der angebundenen Normdatenquelle, z. B. `gnd`, `wikidata`, `geonames`, `viaf`, `aat`, `tgn` oder `iconclass`. Es können nur Quellen gewählt werden, die unter **Einstellungen → Normdatenquellen** aktiviert sind. |

Beispiel:
```json
{"source": "gnd"}
```

Beispiele:
- GND-Datensatz einer Person oder Körperschaft
- GeoNames-Ort mit Koordinaten und automatischer Kartenvorschau
- Wikidata-Referenz für ikonografische oder sachliche Klassifikationen

Das Feld `authority` kann als eigenständiges Schemafeld sowie als Subfeld innerhalb einer Feldgruppe (`group`) verwendet werden. Ausführliche Details siehe [Normdaten & Linked Data](/katalon-docs/administration/normdaten/).

---

### `file` – Datei

Speichert Dateien als Anhang an einem Datensatz, zum Beispiel einen Leihvertrag an einem Vorgang, ein Programmheft-PDF an einem Werk ein Interview-Video an einer Person oder eine Anfahrtsskizze an einem Lagerort. Anhänge an diesem Feld sind keine Medien: Sie erscheinen nicht in der Medienleiste, werden nicht mit IIIF verarbeitet und haben kein Hauptmedium.

:::note[Verfügbar ab Version 1.50.0]
Der Feldtyp Datei ist neu. Er steht für Objekte, Entitäten, Orte, Occurrences und Vorgänge zur Verfügung, nicht für Vokabularterme. Für Sammlungen und Lagerorte gibt es ihn ab Version 1.51.0.
:::

Eigenschaften:

- **Datensatztypen:** Objekt, Entität, Ort, Occurrence, Sammlung, Lagerort und Vorgang.
- **Platzierung:** direkt am Datensatz oder als Unterfeld einer Gruppe. Beispiel: eine wiederholbare Gruppe „Fan-Content“ mit den Unterfeldern Titel, URL, Datei und Kommentar.
- **Wiederholbar:** wie bei anderen Feldern möglich.
- **Sichtbarkeit:** Die Sichtbarkeit richtet sich nach dem Feld, nicht nach der einzelnen Datei. Ist das Feld öffentlich, sind seine Dateien im Portal abrufbar; bei einem Unterfeld müssen Gruppe und Unterfeld öffentlich sein. Vorgänge und Lagerorte erscheinen nie im Portal.
- **Keine Rechteangaben:** Lizenz, Rechteinhaber und Credit-Line gibt es pro Datei nicht.

Zulässige Dateitypen sind PDF, Bilder (JPEG, PNG, TIFF, WebP), Audio (MP3, WAV, OGG) und Video (MP4, WebM). Katalon prüft den Inhalt der Datei, nicht nur die Endung. Word-Dokumente, SVG, HTML, GIF und 3D-Modelle werden abgelehnt. Die Größe ist pro Datei begrenzt; der Standard liegt bei 200 MB, der Betrieb kann ihn ändern.

Dateien dieses Feldes werden in keinem Export ausgegeben (OAI-PMH, LIDO, Export-Mappings) und sind nicht durchsuchbar.

Hochgeladene Dateien werden dem Datensatz erst mit dem Speichern des Formulars zugeordnet. Wird eine Datei aus dem Feld entfernt und gespeichert, ist sie im Portal sofort nicht mehr abrufbar. Die Datei bleibt auf dem Server, bis der Betrieb sie aufräumt, damit eine ältere Version des Datensatzes sie wiederherstellen kann.

Anleitung zum Hochladen und Ansehen von Dateien im Erfassungsformular: [Erste Schritte](/katalon-docs/getting-started/first-steps#dateianhänge-am-feld-datei).

![Schema-Editor mit einem Feld vom Typ Datei und den erweiterten Optionen](../../../assets/screenshots/schema/feld-datei.png)

---

### `group` – Feldgruppe

Fasst mehrere Sub-Felder zu einer wiederholbaren Einheit zusammen (z.B. für strukturierte Angaben, die aus mehreren Werten bestehen). Sub-Felder werden nach dem Anlegen der Gruppe direkt darunter erfasst; erlaubt sind `text`, `richtext`, `date`, `number`, `boolean`, `vocab`, `vocab_free`, `relation`, `authority`, `geo`, `url` und `file`.

:::note[Verfügbar ab Version 1.44.0]
Neben den bisherigen Feldtypen sind auch `richtext`, `geo` und `url` als Sub-Felder in Feldgruppen verfügbar. Kurze Sub-Felder werden im Erfassungsformular automatisch in einem kompakten, mehrspaltigen Raster angeordnet, während `richtext` und `geo` die volle Breite einnehmen.
:::

![Anlegen einer Feldgruppe im Schema-Editor mit Subfeldern und Mehrsprachigkeit](../../../assets/screenshots/schema/feldgruppe-editor.png)

Beispiele:
- Maßangabe (Wert + Einheit)
- Ausstellungsbeteiligung (Ausstellung + Rolle)

:::note[Verfügbar ab Version 1.49.0]
Die Reihenfolge der Sub-Felder lässt sich im Detailbereich der Gruppe mit den Pfeiltasten (nach oben/nach unten) ändern. Das Portal zeigt die Sub-Felder in dieser Reihenfolge.

Mit der Option **Ersten Wert jedes Eintrags im Portal fett darstellen** wird der Wert des ersten Sub-Felds jedes Eintrags auf der Portal-Detailseite fett gesetzt, zum Beispiel ein Titel. Die Einstellung gilt pro Gruppe.
:::

:::note[Verfügbar ab Version 1.50.0]
Als Unterfeld ist auch der Feldtyp `file` erlaubt. Er ist nur verfügbar, wenn die Gruppe zu einem der Datensatztypen aus dem Abschnitt [Datei](#file--datei) gehört. Die Dateien eines Unterfelds sind im Portal nur sichtbar, wenn Gruppe und Unterfeld öffentlich sind.
:::

---

## Cookbook: Datierungstyp (unscharfe/qualifizierte Datierung)

Das `date`-Feld kennt Unschärfe und Zeiträume direkt (siehe Abschnitt „`date` – Datum“). Braucht ein Datensatz mehrere Datierungen mit je eigener Art, etwa Entstehung und Erwerb, bietet sich dieses Muster an:

- **Qualifizierung (circa/vor/nach/exakt)**: eine Kombination aus `group` + `date` + `vocab`:

1. Vokabular anlegen, z.B. `datierungstyp` mit Termen: `exakt`, `circa`, `vor`, `nach`, `undatiert`.
2. Feld vom Typ `group` anlegen, z.B. `datierung` (Label „Datierung").
3. Darunter zwei Sub-Felder anlegen:
   - `datum` (Typ `date`)
   - `typ` (Typ `vocab`, `settings.vocabulary_id` → Vokabular `datierungstyp`)

Ergebnis: pro Datensatz lassen sich mehrere Datierungen mit je eigenem Typ erfassen (z.B. Entstehung „circa 1920", Erwerb „exakt 1955"), und der Typ ist als Vokabularwert facettierbar/durchsuchbar — unabhängig vom Datumswert. Auch die Qualifizierung eines BCE-Datums funktioniert so: `datum = -0043`, `typ = circa` („circa 44 v. Chr.").

---

## Schema unvollständig

:::note[Verfügbar ab Version 1.52.0]
:::

Wird ein Pflichtfeld angelegt oder geändert, prüft Katalon alle Datensätze des betroffenen Typs. Datensätze ohne Wert für das Pflichtfeld erhalten die Markierung **Schema unvollständig**. Die Markierung gilt unabhängig vom Status und ändert nur das Markierungsfeld, nicht Inhalt, Version oder Änderungszeitpunkt des Datensatzes. Die Markierung bleibt auf die Admin-UI beschränkt.

- **Datensatzliste**: Ein Badge **Schema unvollständig** kennzeichnet die betroffenen Zeilen. Der Filter **Schema unvollständig** zeigt nur diese Datensätze.
- **Erfassungsformular**: Ein Hinweis beginnt mit „Schema unvollständig: Mindestens ein Pflichtfeld fehlt.“

Ergänzen Sie das fehlende Pflichtfeld und speichern Sie den Datensatz. Die Markierung entfällt. Wird das Pflichtfeld gelöscht, entfällt sie ebenfalls. Zum Veröffentlichen müssen weiterhin alle Pflichtfelder gefüllt sein.

---

## Subtyp-Felder

Bei Object, Entity, Place, Occurrence und Vorgang kann ein Feld an einen bestimmten Subtyp gebunden werden.

- **Feld ohne `target_subtype`**: Erscheint für alle Datensätze dieses Primärtyps, unabhängig vom Subtyp.
- **Feld mit `target_subtype = "person"`**: Erscheint nur bei Entitäten vom Subtyp `person`.
- **Feld mit `target_subtype = "acquisition"`**: Erscheint nur bei Vorgängen vom Typ `acquisition`.

:::note[Verfügbar ab Version 1.49.0]
Auch im Portal zeigt die Detailseite nur Felder ohne Subtyp und Felder des eigenen Subtyps. Gleich benannte Felder verschiedener Subtypen vermischen sich dort nicht mehr.
:::

:::note[Verfügbar ab Version 1.52.0]
Pflichtfelder eines Subtyps gelten nur für Datensätze dieses Subtyps. Datensätze ohne Subtyp brauchen nur die allgemeinen Felder des Primärtyps. Ein Feld eines anderen Subtyps erscheint im Erfassungsformular nur, solange der Datensatz dafür einen gespeicherten Wert hat, und dann als optionales Feld.
:::

:::note[Verfügbar ab Version 1.52.0]
Ein befülltes Subtyp-Feld lässt sich auf alle Subtypen erweitern. Die vorhandenen Werte bleiben erhalten. Voraussetzung: Der interne Name kommt bei diesem Datensatztyp nur einmal vor.
:::

**Anwendungsfall:**

Eine Entität kann eine Person oder eine Organisation sein. Für Personen braucht man Geburtsdatum und Sterbeort, für Organisationen Gründungsjahr und Rechtsform. Durch Subtyp-Felder lässt sich das Formular entsprechend steuern.

In der Admin-UI kann für jeden Datensatztyp ein vorhandener Subtyp gewählt werden. Wenn das Subtyp-Eingabefeld leer gelassen wird, gilt das Feld für alle Subtypen.

Subtypen werden in der Subtyp-Verwaltung angelegt und serverseitig validiert. Bei Vorgängen werden `loan_out`, `loan_in`, `acquisition`, `conservation`, `object_entry` und `deaccession` als Startbestand angelegt. Wie eigene Vorgangstypen sind sie löschbar, solange kein Vorgang sie verwendet; beim Löschen werden ihre subtyp-spezifischen Felddefinitionen und Formularvarianten deaktiviert. Eigene Vorgangstypen können zusätzlich angelegt und für Felder sowie Formularvarianten verwendet werden.

---

## Schema-Import aus YAML oder JSON

Anstatt Felder einzeln anzulegen, können Felddefinitionen als YAML- oder JSON-Datei importiert werden. Das ist sinnvoll bei der initialen Schema-Konfiguration oder beim Übertrag eines Schemas zwischen Instanzen.

Der Import erfolgt in der Admin-UI unter **Konfiguration → Schemata → Import**.

### Dateiformat

Die Datei beschreibt einen Primärtyp und eine Liste von Feldern:

```yaml
target_type: object
fields:
  - name: title
    label:
      de: Titel
      en: Title
    field_type: text
    is_required: true
    is_repeatable: false
    sort_order: 0

  - name: date_created
    label:
      de: Entstehungsdatum
      en: Date created
    field_type: date
    is_required: false
    is_repeatable: false
    sort_order: 10

  - name: material
    label:
      de: Material
    field_type: vocab
    is_required: false
    is_repeatable: true
    sort_order: 20
    settings:
      vocabulary_id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"

  - name: description
    label:
      de: Beschreibung
    field_type: richtext
    is_required: false
    is_repeatable: false
    sort_order: 30

  - name: photographer
    label:
      de: Fotograf:in
      en: Photographer
    field_type: relation
    is_required: false
    is_repeatable: true
    sort_order: 40
```

Äquivalentes JSON-Format:

```json
{
  "target_type": "object",
  "fields": [
    {
      "name": "title",
      "label": {"de": "Titel", "en": "Title"},
      "field_type": "text",
      "is_required": true,
      "is_repeatable": false,
      "sort_order": 0
    }
  ]
}
```

### Feldspezifikation (vollständig)

| Schlüssel | Typ | Pflicht | Standardwert | Beschreibung |
|---|---|---|---|---|
| `name` | String | Ja | — | Interner Name. Muss innerhalb des Typs eindeutig sein. |
| `label` | Objekt | Nein | `{}` | Labels pro Sprache: `{"de": "...", "en": "..."}` |
| `field_type` | String | Nein | `text` | Einer der gültigen Feldtypen (s.o.) |
| `is_required` | Boolean | Nein | `false` | Pflichtfeld |
| `is_repeatable` | Boolean | Nein | `false` | Wiederholbar |
| `sort_order` | Integer | Nein | Index in Liste | Reihenfolge im Formular |
| `target_subtype` | String | Nein | `null` | Nur für diesen Subtyp gültig |
| `settings` | Objekt | Nein | `{}` | Feldtyp-spezifische Optionen |
| `is_public`, `is_facet`, `is_searchable`, `is_translatable`, `show_in_detail`, `show_in_list`, `detail_slot`, `detail_role` | Boolean bzw. String | Nein | wie beim Anlegen im Formular | Sichtbarkeit und Anzeige des Feldes. Ein nicht öffentliches Feld wird keine Facette, Unterfelder erscheinen nie als Listenspalte. Ab Version 1.54.0. |

### Dry-Run

Wenn die Option **Dry-Run** aktiviert ist, wird die Datei geparst und ausgewertet, aber nichts in die Datenbank geschrieben. Das Ergebnis zeigt:
- Wie viele Felder neu angelegt würden
- Wie viele Felder aktualisiert würden (nur mit Overwrite-Option)
- Wie viele Felder übersprungen würden (bereits vorhanden, kein Overwrite)
- Fehler in der Datei (fehlende Pflichtfelder, ungültige Struktur)

### Overwrite

Standardmäßig werden Felder, die bereits unter dem gleichen `name` existieren, übersprungen. Mit der Option **Bestehende überschreiben** werden bestehende Felder mit den Werten aus der Importdatei aktualisiert.

Der `name` eines Feldes kann nach dem Anlegen nicht mehr geändert werden — er dient als Identifikationsschlüssel beim Import.

### Schema exportieren

:::note[Verfügbar ab Version 1.54.0]
:::

**Export** neben **Import** in der Kopfzeile der Schemata lädt die Felder des gewählten Datensatztyps als YAML-Datei herunter, z. B. `schema-occurrence-work.yaml`. Die Datei hat dasselbe Format wie der Import und lässt sich auf derselben oder einer anderen Instanz wieder einlesen.

- Ist links **Alle / Global** gewählt, enthält die Datei alle Felder des Typs. Bei einem gewählten Subtyp enthält sie die allgemeinen Felder und die Felder dieses Subtyps, also genau die angezeigte Liste.
- Gelöschte Felder fehlen. Feldgruppen enthalten ihre Unterfelder unter `children`.
- Vokabulare stehen mit ihrem Namen in der Datei. Fehlt ein Vokabular auf der Zielinstanz, legt der Import es leer an.
- Sichtbarkeit und Anzeige (öffentlich, Facette, Detail- und Listenansicht) werden mit exportiert und beim Import übernommen.

Für einen Übertrag auf eine andere Instanz die Datei dort mit **Dry-Run** prüfen und danach importieren. Mit **Bestehende überschreiben** gleicht der Import vorhandene Felder an die Datei an.

Feste Relationstypen eigener Relationsfelder sind nicht Teil der Datei. Sie müssen auf der Zielinstanz bereits im Relationstyp-Vokabular stehen, sonst meldet der Import einen Fehler für dieses Feld. Felder für Vokabularbegriffe gehören zu einem bestimmten Vokabular und lassen sich deshalb nur auf derselben Instanz wieder einlesen.

---

## KI-Unterstützung

Die folgenden Funktionen erscheinen nur, wenn unter [Einstellungen → KI](/katalon-docs/administration/einstellungen/#ki) die KI-Anbindung aktiviert und mit Base URL, Modell und API-Key vollständig eingerichtet ist. Jede Anfrage zählt gegen die dort festgelegten Token-Limits und wird im [Audit-Log](/katalon-docs/administration/audit-log/) protokolliert.

### KI-Schema-Assistent

:::note[Verfügbar ab Version 1.1.0]
:::

Über **KI-Assistent** in der Kopfzeile der Feldübersicht öffnet sich ein Chat, in dem sich beschreiben lässt, was erfasst werden soll, z. B. „Ich will historische Postkarten erfassen: Karten haben Absende- und Empfangsort, Datierungen, sind frankiert/unfrankiert und brauchen eine Bildbeschreibung.“ Der Assistent bezieht sich auf den gerade gewählten Datensatztyp und gegebenenfalls den Subtyp.

- Der Assistent fragt bei Bedarf nach und schlägt dann **neue** Felder vor, einschließlich Feldgruppen mit Unterfeldern. Bestehende Felder ändert er nie.
- Benötigt ein vorgeschlagenes Vokabularfeld ein Vokabular, das es noch nicht gibt, schlägt er es mit vor (Kennzeichnung **Neues Vokabular**).
- Im Vorschlag lassen sich einzelne Felder abwählen. **Übernehmen** legt nur die ausgewählten Felder an (und die dafür nötigen Vokabulare); nicht ausgewählte Felder werden übersprungen. Das Ergebnis wird pro Feld angezeigt.
- Nur für Administratoren; für Vokabularbegriffe (`vocabulary_term`) steht der Assistent nicht zur Verfügung.

Die angelegten Felder sind normale Felddefinitionen und sollten vor dem produktiven Einsatz geprüft werden, insbesondere Feldtypen, Pflichtfeld-Einstellungen und die Sichtbarkeit im Portal.

### KI-Vorschläge für ein Feld einrichten

:::note[Verfügbar ab Version 0.3.3]
Für Unterfelder von Feldgruppen ab Version 0.7.4.
:::

Für Felder der Typen `text`, `richtext`, `vocab_free`, `date`, `number` und `boolean` lässt sich im Feldformular **KI-Assistent für dieses Feld aktivieren** setzen. Unterfelder einer Feldgruppe bieten dieselbe Option (ohne `richtext`). Dann stehen folgende Einstellungen zur Verfügung:

| Einstellung | Bedeutung |
|---|---|
| **Modus** | **Nur Textkontext** oder **Bild + Textkontext**. Im Bildmodus wird das Primärmedium des Datensatzes mitgeschickt, verkleinert auf höchstens 1024 Pixel Kantenlänge. Ohne Primärmedium bricht die Anfrage mit einer Fehlermeldung ab. |
| **Prompt** | Anweisung an das Modell, z. B. „Beschreibe das Bild in 2–3 Sätzen auf Deutsch.“ Pflicht, sobald die KI für das Feld aktiv ist. |
| **Weitere Felder als Kontext** | Werte weiterer Felder desselben Datensatzes, die mitgeschickt werden. Bei Unterfeldern werden die übrigen Werte derselben Gruppeninstanz automatisch mitgesendet. |
| **Vorhandenen Feldwert als Kontext mitsenden** | Schickt den aktuellen Feldwert mit, etwa um einen bestehenden Text überarbeiten zu lassen. |

Was an den KI-Anbieter geht, legt diese Konfiguration fest: Prompt, Feldbeschreibung, die ausgewählten Kontextfelder und gegebenenfalls das Bild. Für interne oder vertrauliche Angaben sollte daher geprüft werden, welche Felder als Kontext ausgewählt sind.

### KI-Vorschläge im Formular verwenden

:::note[Verfügbar ab Version 1.39.0]
Prüfdialog vor dem Übernehmen.
:::

Bei eingerichteten Feldern erscheint im Bearbeitungsformular die Schaltfläche **KI-Vorschlag**. Der Datensatz muss dafür bereits einmal gespeichert sein.

- Der Vorschlag öffnet sich in einem Dialog neben dem aktuellen Wert. Er lässt sich dort bearbeiten, **Übernehmen** setzt ihn ins Feld, **Verwerfen** lässt das Feld unverändert. Gespeichert wird erst mit dem Speichern des Datensatzes.
- Meldet das Modell Unsicherheit, erscheint ein Hinweis („KI-Hinweis für …“) über dem Formular.
- Übernommene Werte werden als KI-generiert markiert, siehe [KI-generierte Feldwerte kennzeichnen](/katalon-docs/administration/audit-log/#ki-generierte-feldwerte-kennzeichnen).
- KI-Vorschläge können Katalogisierer, Redakteure und Administratoren erstellen, Betrachter nicht.

---

## Validierungs-Regex für Text-Felder

Für Felder vom Typ `text` kann ein regulärer Ausdruck als Validierungsregel hinterlegt werden. Bei der Dateneingabe wird der eingegebene Wert gegen diesen Ausdruck geprüft.

Der Ausdruck wird in `settings.validation_regex` gespeichert:

```json
{"validation_regex": "^\\d{4}$"}
```

**Nützliche Beispiele:**

| Anwendungsfall | Ausdruck |
|---|---|
| Vierstellige Jahreszahl | `^\d{4}$` |
| ISBN-13 | `^97[89]-[0-9]{10}$` |
| ISSN | `^\d{4}-\d{3}[\dX]$` |
| DOI | `^10\.\d{4,}/.+$` |
| GND-ID (numerisch) | `^\d{8,10}[\dX]$` |

In der Admin-UI gibt es ein Eingabefeld für den Regex direkt im Feld-Formular (nur sichtbar wenn `field_type = text`).

---

## Typvalidierung und Datenintegrität

:::note[Verfügbar ab Version 1.34.0]
Katalon validiert beim Speichern eines Datensatzes alle Metadaten serverseitig strikt gegen die im Schema deklarierten Feldtypen:

- **Zahlen (`number`):** Nur echte Zahlen (Ganz- oder Fließkommazahlen bzw. `null`) werden akzeptiert; Zeichenketten werden abgewiesen.
- **Wahrheitswerte (`boolean`):** Erfordern echte Booleans (`true`/`false` oder `null`).
- **Datumsangaben (`date`):** Werden als ISO-8601-Datum geprüft (Jahr, Jahr-Monat oder Tag; negative Jahre für v. Chr.). Optional mit Unschärfe `~` (ca.), `?` (unsicher) oder `~?` (beides) sowie als Zeitraum `START/END` mit offenen Enden.
- **Geokoordinaten (`geo`):** Werden auf gültige Koordinatenangaben bzw. GeoJSON-Strukturen validiert.
- **Vokabulare (`vocab`, `vocab_free`):** Referenzierte Term-IDs werden auf Existenz in der Datenbank geprüft. Historische Werte von nachträglich gelöschten Begriffen werden bei der Aktualisierung bestehender Datensätze toleriert.
- **Gruppen (`group`):** Alle Unterfelder einer Gruppe werden rekursiv typgeprüft.
:::

---


## Vokabularfelder konfigurieren

Um ein `vocab`-Feld mit einem Vokabular zu verknüpfen:

1. Sicherstellen, dass das gewünschte Vokabular unter **Konfiguration → Vokabulare** existiert.
2. Die UUID des Vokabulars kopieren (in der Detailansicht sichtbar).
3. Das Feld anlegen oder bearbeiten, Feldtyp `Vokabular` wählen.
4. Im Feld `settings.vocabulary_id` die UUID eintragen.

Beim Anlegen über den Schema-Import: Die UUID in `settings.vocabulary_id` einsetzen (siehe Beispiel oben).

Ohne `vocabulary_id` zeigt das Feld in der Erfassung eine leere Auswahlliste.
