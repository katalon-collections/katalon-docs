---
title: "Katalon – Schema Management"
---

## Overview

The schema determines which fields a record of a given primary type has. Management happens in the admin UI under **Configuration → Schemas**. Fields can be created, edited, and deleted without database migrations.

For a complete example configuration with relation fields and a following procedure, see [Walkthrough: setting up your own collection](/katalon-docs/en/getting-started/eigene-sammlung). More reusable configurations are available in the [Cookbook](/katalon-docs/en/administration/cookbook).

Only users with the `admin` or `superuser` role can create, change, or delete fields.

---

## Creating fields (admin UI)

1. Open the admin UI, select **Schemas** in the left menu.
2. Select the primary type on the left (Objects, Entities, Places, Occurrences).
3. Click **New field** at the top right.
4. Fill in the field properties in the form and save.

After saving, the field is immediately visible in all data-entry forms. Existing records stay saved. If the field is required, Katalon marks the affected records as "Schema incomplete" (see the section "Schema incomplete").

### Deleting fields and legacy data (legacy fields)

Deleting a field is a soft delete: the field is marked as `is_deleted` and removed from the schema configuration and from new input forms. Field values already stored in existing records remain untouched in the database.

:::note[Available from version 1.34.0]
When an existing record is opened that still contains values for a field that has since been removed, the data-entry form shows these values in a separate area as **"Not in schema"** (legacy fields):

- The stored values remain fully readable and are not lost when the record is saved.
- Cataloging staff can specifically clean up no-longer-needed legacy data via **"Remove value"**.
- The presence of such legacy data does not block saving the rest of the record.
:::

### Restoring fields

Deleted fields can be reactivated from the field list via **"Restore"**. Katalon
validates this server-side:

- If the field is a subfield of a field group, the parent group must be active —
  deleted parent groups must be restored themselves first.
- The internal field name and any configured detail role must not collide with an
  active field created in the meantime; Katalon reports an error instead of a silent
  conflict.
- Restoring a field group automatically reactivates its deleted subfields as well.
  Individual subfields can also be restored separately via the restore button in the
  group's detail view.

:::note[Available from version 1.37.0]
Collision and parent checks on restore, plus cascading restore of a field group's
subfields.
:::

Directly below the label, a multilingual **help text** can be set. It appears in the data-entry form as a small info icon (?) next to the field label and shows entry guidance, conventions, or examples for this field when clicked — useful for things like date formats, controlled-vocabulary conventions, or internal abbreviations that aren't obvious from the field label alone.

:::note[Available from version 1.30.0]
:::

---

## Properties of a field definition

In the field form, the basic options **Required**, **Repeatable**, and — where applicable — **Multilingual** remain directly visible. Field-type-specific settings such as vocabulary, relation, or authority source also appear directly on the field. Sort order, portal and search display, public API output, facets, validation, default value, locking, and AI configuration are under **Advanced options**.

| Property | Required | Description |
|---|---|---|
| `name` | Yes | Internal identifier (lowercase, underscores). Immutable after creation. Example: `photographer` |
| `label.de` | Recommended | German display label. Appears in the UI. |
| `label.en` | Optional | English display label. |
| `help_text.de` / `help_text.en` | Optional | Help text shown to cataloging staff in the data-entry form next to the field label as an info icon (e.g. entry guidance or conventions for the field). |
| `field_type` | Yes | Field type (see below). |
| `is_required` | No | If set, the field must be filled in when saving a record. |
| `is_repeatable` | No | If set, multiple values can be stored per record. |
| `sort_order` | No | Numeric sort order in the form. Smaller numbers appear first. |
| `target_subtype` | No | If set, the field only applies to the specified subtype. |
| `is_public` | No | Active by default. If the **"Output publicly via APIs"** option is disabled, the value remains visible to logged-in staff, but is published neither in the public portal nor via anonymous REST, search, OAI, or IIIF output. |
| `detail_slot` | No | Assigns the field to the main area or the sidebar on public detail pages. Default: sidebar. |
| `detail_role` | No | Can mark the field as a description. Only one description field is allowed per record type and subtype. |
| `settings` | No | Field-type-specific options as a JSON object (see below). |

## Public and internal fields

The visibility of a field in a detail or list view is not access control. For data such as internal notes, contact details, or not-yet-published provenance information, **"Output publicly via APIs"** must additionally be disabled.

The stored value is then not deleted and remains available in the admin UI and in authenticated API responses. However, Katalon removes it server-side from all anonymous output channels: public portal, public REST responses, search index and facets, OAI-PMH, and IIIF manifests. This also applies to individual sub-fields of a group.

:::note[Available from version 1.50.0]
For files in the **File** field type, the same rule applies through the field: files of a public field can be retrieved in the portal, files of a non-public field cannot. A single file cannot be hidden on its own. For internal files next to public ones, create a second, non-public field. Details: [File field type](#file--file).
:::

:::note[Available from version 1.26.0]
(De)activating **"Output publicly via APIs"** changes the content of the search index and automatically triggers a rebuild in the background. For larger holdings (tens of thousands of records), it can take a few minutes until the change is fully effective in the portal. Simply toggling a **facet** on or off (in the admin settings under Facets), by contrast, needs no rebuild and takes effect immediately — see [Portal Search](../../integration/portal-suche).
:::

## Arranging fields on portal detail pages

In the field form, **Detail page area** determines whether a public field appears in the main area or the sidebar. With **Detail page role: Description**, a field is used as the central description text. Only one field per record type and subtype can have this role.

The position of the entire sidebar is not set per field, but globally under **Settings → Portal** to left or right. Fields that are not output publicly do not appear in the portal, regardless of these layout settings.

## System fields: `idno` and `label`

Every record of the seven main types (Objects, Entities, Places, Occurrences, Procedures, Collections, Storage Locations) has, in addition to the freely configurable fields, two fixed system fields: `idno` (ID no.) and `label` (title). In the schema editor they are always shown at the very top of the field list, marked **System**, and cannot be deleted or reordered. In the data-entry form they appear as separate inputs in the **Core data** area, not in the freely sortable metadata section below. For both, only the multilingual display name (Label DE/EN) and the help text remain customizable — field type, required status, repeatability, and the other structural settings are fixed.

**`idno`** is the record's institutional/professional identifier (inventory number, call number, location number, or similar) in addition to the internal record ID, which is not visible to users. It is a required field when saving a public or internal record. To avoid manual entry, set up an automatic numbering scheme for the respective main type under **Settings → ID Schemas** — then `idno` is assigned automatically when the record is created (see e.g. [Storage Locations](/katalon-docs/en/administration/lagerorte) for an example of this configuration).

**`label`** is the record's title or designation and is also required. If an object has no sensible title of its own — for example, an unnamed piece of ephemera or a scientific sample without a title — cataloging staff assign a short substitute title in square brackets themselves, e.g. `[Untitled]` or, more descriptively, `[Basalt sample, find location X]`. This bracket convention follows common cataloging standards (RDA "devised title", ISAD(G) "supplied title") and marks the title as supplied by the cataloger rather than taken from the object itself. Katalon does not assign such a substitute title automatically.

:::note[Available from version 1.34.0]
:::

---

## All field types

### `text` – Single-line free text

For short texts without formatting. Can be validated with a regex.

Examples:
- Title
- Inventory number (as an additional identifier alongside `idno`)
- ISBN, ISSN, DOI
- Manufacturer designation

**Settings:**

| Key | Type | Description |
|---|---|---|
| `validation_regex` | String | Optional regular expression. Input is checked against this expression on save. |

Example:
```json
{"validation_regex": "^97[89]-[0-9]{10}$"}
```

---

### `richtext` – Multi-line formattable text

For longer descriptions with simple formatting (headings, bold, italic, lists, links).

:::note[Available from version 1.44.0]
Input uses a WYSIWYG editor and is stored as clean Markdown. In XML exports (LIDO, METS/MODS, `oai_dc`), Markdown is automatically converted to plain text without markup characters.
:::

Examples:
- Description text
- Provenance information
- Conservation notes

---

### `date` – Date

Accepts year, year-month, and day-level values, as well as uncertainty, date ranges, and open intervals. Entry in the data-entry form and display in the admin UI and the portal use the same notation.

:::note[Available since version 1.52.0]
Entry and display of dates in the admin UI match the portal, including "43 BCE", "ca. 1900", "before 1800", "after 1800", "1900 (uncertain)", and ranges.
:::

| Entry | Stored value | Display |
|---|---|---|
| `1923`, `1923-05`, `1923-05-14` | `1923`, `1923-05`, `1923-05-14` | unchanged |
| `43 BCE` or `-43` | `-0042` | `43 BCE` |
| `ca. 1900` | `1900~` | `ca. 1900` |
| `1900 (uncertain)` | `1900?` | `1900 (uncertain)` |
| `ca. 1900 (uncertain)` | `1900~?` | `ca. 1900 (uncertain)` |
| `before 1800` | `/1800` | `before 1800` |
| `after 1800` | `1800/` | `after 1800` |
| `1800 to 1900` | `1800/1900` | `1800–1900` |

**Years BCE**: Enter `43 BCE` or `-43`, and Katalon stores `-0042`. Stored values, the API, imports and exports use the ISO 8601 year numbering with year 0: 1 BCE = `0000`, 43 BCE = `-0042`, 44 BCE = `-0043`. The calendar button in the form is available only for plain dates without BCE, uncertainty or range.

#### Entry formats and display format

:::note[Available since version 1.54.0]
:::

In the data-entry form you can type day-level dates in the common notations: `26.11.1980`, `26/11/1980`, `26-11-1980`, `1980-11-26`, `1980/11/26` or `1980.11.26`. Months work as `11.1980` or `11/1980`. With slashes and hyphens the day comes first, then the month. Separate ranges with `to`, `–` or ` - ` with spaces, for example `1.6.1980 - 26.6.1980`. Two-digit years are rejected because the century would be unclear.

Set how a date is displayed in the schema editor under **Display format**. Without a pattern, dates appear in ISO form (`1980-11-26`). Pick a preset or assemble a pattern by clicking the token and separator buttons in the editor — typing or editing the pattern directly also works:

| Token | Meaning | Example for 26 June 1980 |
|---|---|---|
| `d` / `dd` | day | `26` / `26` |
| `M` / `MM` | month number | `6` / `06` |
| `MMM` / `MMMM` | month name, short / long | `Jun` / `June` (German `Juni` / `Juni`) |
| `y` / `yy` / `yyyy` | year | `1980` / `80` / `1980` |
| `EEE` / `EEEE` | weekday, short / long | `Thu` / `Thursday` |
| `'text'` | literal text | `'on'` gives `on` |

`EEEE, MMMM d, yyyy` gives "Thursday, June 26, 1980", for example. Each language has its own pattern, for German for example `EEEE, d. MMMM yyyy` ("Donnerstag, 26. Juni 1980"). Month and weekday names follow the display language. A language without its own pattern uses the first pattern set, with translated names. Month and year values leave out the missing parts with their separators: the same pattern shows `1980-06` as "June 1980" and `1980` as "1980". Additions such as "ca.", "(uncertain)", "BCE" and ranges are kept. The format applies in the portal, in the admin list and as a preview below the input field. Values are still stored as ISO, and the API, imports and exports use ISO as well.

Examples of fields:
- Date created
- Date acquired
- Exhibition date

---

### `number` – Numeric value

For integer or decimal numbers.

Examples:
- Height in millimeters
- Weight in grams
- Edition (count)
- Page count

---

### `boolean` – Yes/No

For binary properties.

Examples:
- Is digitized?
- Is conserved?
- Contains personal data?

---

### `vocab` – Vocabulary field

Allows selecting a term from a controlled vocabulary. The associated vocabulary is referenced in `settings.vocabulary_id`.

**Settings:**

| Key | Type | Description |
|---|---|---|
| `vocabulary_id` | UUID | ID of the vocabulary from vocabulary management. Required for `vocab` fields. |

Example:
```json
{"vocabulary_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"}
```

The vocabulary's UUID can be found in the admin UI under **Configuration → Vocabularies**.

:::note[Available from version 1.25.2]
Hierarchy browser: For hierarchical vocabularies (broader/narrower), in addition
to text search, the tree can be browsed directly in the field. The tree button
to the right of the input field opens the structure view; the "Search" and
"Structure" tabs switch between the two modes. The arrows in front of a term
expand or collapse the next deeper level; clicking the term itself applies it
to the field. The selected term continues to show its parent path
(broader chain) as a breadcrumb.
:::

Examples of fields:
- Material type (vocabulary: Materials)
- Camera type (vocabulary: Camera types)
- Genre (vocabulary: Genres)


:::tip[Best practice: license and rights fields]
License and rights information (e.g. Creative Commons, RightsStatements.org) should **never be a free-text field** (`text`), but always a controlled vocabulary field (`vocab`) with a stored canonical URI, to meet requirements for machine-readable metadata (e.g. ECHOES D6.2, Europeana, DDB).
👉 See the recipe in [Cookbook: Machine-readable licenses and rights statements](/katalon-docs/en/administration/cookbook#machine-readable-licenses-and-rights-statements-echoes--fair).
:::
---

### `vocab_free` – Vocabulary field with free text

Text input with an optional vocabulary as an autocomplete source. Unlike `vocab`, the entered value is not bound to a term in the vocabulary — the user can enter any text or choose a suggestion from the autocomplete list.

**UX difference from `vocab`:**

| | `vocab` | `vocab_free` |
|---|---|---|
| Input | Strict picker, only vocabulary terms selectable | Free-text field with optional suggestions |
| Stored format | `{"id": "uuid", "label": "Term"}` | `"Term"` (plain string) |
| Referential integrity | Term ID stays linked | No referential link |

**Settings:**

| Key | Type | Description |
|---|---|---|
| `vocabulary_id` | UUID | Optional. Vocabulary whose terms are shown as autocomplete suggestions. Without it: plain free-text field without suggestions. |

:::note[Available from version 1.25.2]
If a hierarchical vocabulary is set, the hierarchy browser is also available
here (tree button to the right of the input field): terms can be clicked
through the structure instead of being searched for; free entry remains
possible as well.
:::

Example:
```json
{"vocabulary_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"}
```

Examples of fields:
- Technique / production method (many free-text variants, vocabulary as help)
- Keyword (free entry, but control over known terms)

---

### `relation` – Link to another record

Links the record to another record (Object, Entity, Place, or Occurrence). The relation is stored in the `relations` table.

Examples:
- Photographer → Entity (person)
- Place of capture → Place
- Based on → Object (another object)
- Copy of → Occurrence (a bibliographic work)

Relation fields are intended for domain-named relationships in the
data-entry form, such as "Author" or "Place of capture". They can set a
target type, a relation-type vocabulary, and optionally a fixed relation
type. Without a fixed type, the cataloger can choose a suitable type from the
vocabulary. With a fixed type, exactly that semantics is used.


:::note[Available from version 1.49.0]
If you edit a relation field while the same relationship already exists as a field in the opposite direction (for example "belongs to work" on the expression and "Expression" on the work), the schema editor shows a hint. Saving remains possible. Links automatically appear on the target record as an incoming relationship with the relation type's inverse label; an additional field has to be maintained separately and can drift apart.
:::

The relationships card of a saved record is not a second editing surface
for such fields: it shows the complete relationship graph and only adds
further, free relationships to other main types. This way, a domain-configured
relationship remains editable in its associated form field, while additional
graph relationships remain possible as well.

For portal search, a relation field can pull selected fields of its target
type (`inherited_fields`, option **Also display fields of the target record**)
into the search index and display them directly below the linked entry on the
detail page. A fixed relation type restricts these values in the index to the
corresponding relationship; without a fixed type, values from all
relationships to the chosen target type are pulled in.

:::note[Available from version 1.46.0]
When a relation field targets **Place (`place`)**, you can also enable **Show map of the linked place on the detail page** (`show_place_map`). If the linked place has base coordinates (`lat`/`lon`), the portal renders an interactive map directly below the relation field; for fictional places or places without coordinates, the map is omitted automatically.
:::

---

### `geo` – Geographic coordinates

Stores a geographic point (`lat`, `lon`) and optionally an uncertainty radius in meters (`accuracy_m`, e.g. for approximate find spots). For Place (`place`) records, base coordinates are additionally stored as PostGIS geometry.

:::note[Available from version 1.44.0]
In the data-entry form (both in `geo` schema fields and, since version 1.46.0, in the base coordinates of Place records), an interactive map with place search (OpenStreetMap Nominatim) can be opened: clicking the map or selecting a search result populates latitude and longitude. In the portal, the point is shown on a map, including an uncertainty circle when `accuracy_m` is set. `geo` can also be used as a sub-field inside a field group (`group`).
:::

Example of the stored value:
```json
{"lat": 52.520008, "lon": 13.404954, "accuracy_m": 250}
```

Examples:
- Exact place of capture of a photograph
- Approximate find location of an object with uncertainty radius

---

### `url` – Web link

Stores an external link with an optional link title. The URL is validated on
save and displayed as clickable in the admin UI and portal.

Examples:
- Digitized copy in an external repository
- Project or exhibition page
- Already-assigned external identifier with a target page

A value consists of a URL and an optional title:

```json
{"value": "https://example.org/digitalisat/42", "label": "Digitized copy"}
```

---

### `pid` – Persistent identifier

For a persistent identifier assigned by Katalon. PID fields are read-only in
the data-entry form: staff select **Reserve** to assign an identifier;
afterwards it is displayed as a resolver link.
When publishing, Katalon automatically reserves missing, configured PIDs.
If assignment fails, publishing is aborted.

**Settings:**

| Key | Type | Description |
|---|---|---|
| `pid_provider` | String | `ark` or `dnb_urn`. Sets the assignment service. Only fully configured services can be selected. |

Example:
```json
{"pid_provider": "ark"}
```

Examples:
- ARK for a public record
- DNB URN for a published record

If no service is operational, the `pid` field type is not available for new
fields. Already-assigned PIDs remain visible even if their service is
later disabled.


### `authority` – Authority-data field

For normalized entities and identifiers from connected external sources (GND, Wikidata, GeoNames, VIAF, Getty AAT, Getty TGN, ICONCLASS).

In the data-entry form, the field offers an interactive autocomplete search against the external API in real time. On selection, identifier, label, description, and, where applicable, geo-coordinates (GeoNames) are stored and displayed as a clickable link to the original source.

**Settings:**

| Key | Type | Description |
|---|---|---|
| `source` | String | ID of the connected authority source, e.g. `gnd`, `wikidata`, `geonames`, `viaf`, `aat`, `tgn`, or `iconclass`. Only sources enabled under **Settings → Authority Sources** can be selected. |

Example:
```json
{"source": "gnd"}
```

Examples:
- GND record for a person or corporate body
- GeoNames place with coordinates and automatic map preview
- Wikidata reference for iconographic or subject classifications

The `authority` field can be used both as a standalone schema field and as a sub-field within a field group (`group`). For full details see [Authority Data & Linked Data](/katalon-docs/en/administration/normdaten/).

---

### `file` – File

Stores files as attachments on a record, for example a loan agreement on a procedure, a programme booklet PDF on a work, an interview video on a person, or a directions sketch on a storage location. Attachments in this field are not media: they do not appear in the media bar, are not processed with IIIF, and have no primary media.

:::note[Available from version 1.50.0]
The File field type is new. It is available for objects, entities, places, occurrences, and procedures, not for vocabulary terms. For collections and storage locations it is available since version 1.51.0.
:::

Properties:

- **Record types:** object, entity, place, occurrence, collection, storage location, and procedure.
- **Placement:** directly on the record or as a sub-field of a group. Example: a repeatable group "Fan content" with the sub-fields title, URL, file, and comment.
- **Repeatable:** possible, like other fields.
- **Visibility:** visibility follows the field, not the individual file. If the field is public, its files can be retrieved in the portal; for a sub-field, the group and the sub-field must both be public. Procedures and storage locations never appear in the portal.
- **No rights information:** there is no licence, rights holder, or credit line per file.

Permitted file types are PDF, images (JPEG, PNG, TIFF, WebP), audio (MP3, WAV, OGG), and video (MP4, WebM). Katalon checks the content of the file, not only its extension. Word documents, SVG, HTML, GIF, and 3D models are rejected. The size limit applies per file; the default is 200 MB, and the operator can change it.

Files in this field are not output in any export (OAI-PMH, LIDO, export mappings) and are not searchable.

Uploaded files are linked to the record only when the form is saved. If a file is removed from the field and the record is saved, the file is no longer retrievable in the portal at once. The file stays on the server until the operator cleans it up, so that an earlier version of the record can restore it.

For how to upload and view files in the record form, see [First steps](/katalon-docs/en/getting-started/first-steps#file-attachments-in-the-file-field).

![Schema editor with a field of type File and the advanced options](../../../../assets/screenshots/schema/feld-datei.png)

---

### `group` – Field group

Combines several sub-fields into a repeatable unit (e.g. for structured information consisting of several values). Sub-fields are created directly below the group after it is created; allowed types are `text`, `richtext`, `date`, `number`, `boolean`, `vocab`, `vocab_free`, `relation`, `authority`, `geo`, `url`, and `file`.

:::note[Available from version 1.44.0]
In addition to the previously supported field types, `richtext`, `geo`, and `url` are now also available as sub-fields in field groups. Short sub-fields are automatically arranged in a compact multi-column grid in the data-entry form, while `richtext` and `geo` span the full width.
:::

![Creating a field group in the schema editor with sub-fields and multilingual support](../../../../assets/screenshots/schema/feldgruppe-editor.png)

Examples:
- Dimension (value + unit)
- Exhibition participation (exhibition + role)

:::note[Available from version 1.49.0]
You can change the order of the sub-fields with the up/down buttons in the group's detail panel. The portal shows the sub-fields in that order.

The option **Show the first value of each entry in bold in the portal** sets the value of the first sub-field of each entry in bold on the portal detail page, for example a title. The setting applies per group.
:::

:::note[Available from version 1.50.0]
The `file` type is also allowed as a sub-field. It is available only if the group belongs to one of the record types in the [File](#file--file) section. Files in a sub-field are visible in the portal only if the group and the sub-field are both public.
:::

---

## Cookbook: Dating type (uncertain/qualified dating)

The `date` field handles uncertainty and date ranges directly (see the section "`date` – Date"). If a record needs several datings, each with its own type, for example creation and acquisition, this pattern fits:

- **Qualification (circa/before/after/exact)**: a combination of `group` + `date` + `vocab`:

1. Create a vocabulary, e.g. `dating_type` with terms: `exact`, `circa`, `before`, `after`, `undated`.
2. Create a field of type `group`, e.g. `dating` (label "Dating").
3. Create two sub-fields under it:
   - `date` (type `date`)
   - `type` (type `vocab`, `settings.vocabulary_id` → vocabulary `dating_type`)

Result: multiple datings, each with its own type, can be captured per record (e.g. creation "circa 1920", acquisition "exact 1955"), and the type is facetable/searchable as a vocabulary value — independent of the date value. Qualifying a BCE date also works this way: `date = -0043`, `type = circa` ("circa 44 BCE").

---

## Schema incomplete

:::note[Available since version 1.52.0]
:::

When a required field is added or changed, Katalon checks all records of the affected type. Records without a value for the required field receive the marker **Schema incomplete**. The marker applies regardless of status and changes only the marker itself, not the content, version, or modification time of a record. The marker stays in the admin UI.

- **Record list**: A badge **Schema incomplete** marks the affected rows. The filter **Schema incomplete** shows only these records.
- **Data-entry form**: A notice begins with "Schema incomplete: At least one required field is missing."

Fill in the missing required field and save the record. The marker disappears. It also disappears when the required field is deleted. Publishing still requires all required fields to be filled.

---

## Subtype fields

For Object, Entity, Place, Occurrence, and Procedure, a field can be bound to a specific subtype.

- **Field without `target_subtype`**: Appears for all records of this primary type, regardless of subtype.
- **Field with `target_subtype = "person"`**: Appears only for entities of subtype `person`.
- **Field with `target_subtype = "acquisition"`**: Appears only for procedures of type `acquisition`.

:::note[Available from version 1.49.0]
The portal detail page also shows only fields without a subtype and fields of the record's own subtype. Fields with the same name in different subtypes no longer mix there.
:::

:::note[Available since version 1.52.0]
Required fields of a subtype apply only to records of that subtype. Records without a subtype need only the general fields of the primary type. A field of another subtype appears in the data-entry form only while the record holds a stored value for it, and then as an optional field.
:::

:::note[Available from version 1.52.0]
A subtype field that already holds data can be widened to all subtypes. Existing values are kept. Requirement: the internal name occurs only once for this record type.
:::

**Use case:**

An entity can be a person or an organization. Persons need a date of birth and place of death, organizations need a founding year and legal form. Subtype fields let you control the form accordingly.

In the admin UI, an existing subtype can be selected for each record type. If the subtype input field is left empty, the field applies to all subtypes.

Subtypes are created in subtype management and validated server-side. For procedures, `loan_out`, `loan_in`, `acquisition`, `conservation`, `object_entry`, and `deaccession` are created as the initial set. Like custom procedure types, they can be deleted as long as no procedure uses them; deleting one deactivates its subtype-specific field definitions and form variants. Custom procedure types can additionally be created and used for fields and form variants.

---

## Schema import from YAML or JSON

Instead of creating fields one by one, field definitions can be imported as a YAML or JSON file. This is useful for initial schema configuration or when transferring a schema between instances.

The import happens in the admin UI under **Configuration → Schemas → Import**.

### File format

The file describes a primary type and a list of fields:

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

Equivalent JSON format:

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

### Field specification (complete)

| Key | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | String | Yes | — | Internal name. Must be unique within the type. |
| `label` | Object | No | `{}` | Labels per language: `{"de": "...", "en": "..."}` |
| `field_type` | String | No | `text` | One of the valid field types (see above) |
| `is_required` | Boolean | No | `false` | Required field |
| `is_repeatable` | Boolean | No | `false` | Repeatable |
| `sort_order` | Integer | No | Index in list | Order in the form |
| `target_subtype` | String | No | `null` | Only valid for this subtype |
| `settings` | Object | No | `{}` | Field-type-specific options |
| `is_public`, `is_facet`, `is_searchable`, `is_translatable`, `show_in_detail`, `show_in_list`, `detail_slot`, `detail_role` | Boolean or string | No | as when creating the field in the form | Visibility and display of the field. A non-public field never becomes a facet, sub-fields never appear as list columns. From version 1.54.0. |

### Dry run

If the **Dry run** option is enabled, the file is parsed and evaluated, but nothing is written to the database. The result shows:
- How many fields would be newly created
- How many fields would be updated (only with the overwrite option)
- How many fields would be skipped (already present, no overwrite)
- Errors in the file (missing required fields, invalid structure)

### Overwrite

By default, fields that already exist under the same `name` are skipped. With the **Overwrite existing** option, existing fields are updated with the values from the import file.

A field's `name` cannot be changed after creation — it serves as the identification key on import.

### Exporting a schema

:::note[Available from version 1.54.0]
:::

**Export** next to **Import** in the header of the schema screen downloads the fields of the selected record type as a YAML file, e.g. `schema-occurrence-work.yaml`. The file uses the import format and can be read back on the same or another instance.

- With **All / Global** selected on the left, the file holds every field of the type. With a subtype selected, it holds the generic fields plus that subtype's fields, exactly the list on screen.
- Deleted fields are left out. Field groups carry their sub-fields under `children`.
- Vocabularies appear by name. If a vocabulary is missing on the target instance, the import creates it empty.
- Visibility and display settings (public, facet, detail and list view) are exported and applied on import.

To transfer a schema to another instance, check the file there with **Dry run** first, then import it. With **Overwrite existing**, the import brings existing fields in line with the file.

Fixed relation types of custom relation fields are not part of the file. They must already exist in the relation type vocabulary of the target instance, otherwise the import reports an error for that field. Fields for vocabulary terms belong to one specific vocabulary and can therefore only be read back on the same instance.

---

## AI assistance

The following features only appear when the AI connection is enabled under [Settings → AI](/katalon-docs/en/administration/einstellungen/#ai) and fully set up with base URL, model, and API key. Every request counts against the token limits configured there and is logged in the [Audit Log](/katalon-docs/en/administration/audit-log/).

### AI schema assistant

:::note[Available since version 1.1.0]
:::

**AI Assistant** in the header of the field overview opens a chat in which you describe what should be recorded, e.g. “I want to catalog historical postcards: cards have a sender and recipient location, dates, are stamped or unstamped, and need an image description.” The assistant works on the currently selected record type and, if set, the subtype.

- The assistant asks follow-up questions if needed and then proposes **new** fields, including field groups with sub-fields. It never changes existing fields.
- If a proposed vocabulary field needs a vocabulary that doesn't exist yet, it proposes that too, marked as a new vocabulary.
- Individual fields can be deselected in the proposal. Applying the proposal creates only the selected fields (and the vocabularies they need); deselected fields are skipped. The result is shown per field.
- Administrators only; not available for vocabulary terms (`vocabulary_term`).

The created fields are ordinary field definitions and should be reviewed before production use, in particular field types, required settings, and portal visibility.

### Setting up AI suggestions for a field

:::note[Available since version 0.3.3]
For sub-fields of field groups since version 0.7.4.
:::

For fields of type `text`, `richtext`, `vocab_free`, `date`, `number`, and `boolean`, the field form offers **Enable AI assistant for this field**. Sub-fields of a field group offer the same option (without `richtext`). The following settings are then available:

| Setting | Meaning |
|---|---|
| **Mode** | **Text context only** or **Image + text context**. In image mode, the record's primary medium is sent along, scaled down to at most 1024 pixels on the longest side. Without a primary medium, the request fails with an error. |
| **Prompt** | Instruction for the model, e.g. “Describe the image in 2–3 sentences.” Required once AI is enabled for the field. |
| **Additional fields as context** | Values of other fields of the same record that are sent along. For sub-fields, the other values of the same group instance are sent automatically. |
| **Send existing field value as context** | Sends the current field value, e.g. to have an existing text revised. |

This configuration determines what is sent to the AI provider: prompt, field description, the selected context fields, and the image if applicable. For internal or confidential information, check which fields are selected as context.

### Using AI suggestions in the form

:::note[Available since version 1.39.0]
Review dialog before applying.
:::

For configured fields, the edit form shows an **AI suggestion** button. The record must have been saved at least once.

- The suggestion opens in a dialog next to the current value. It can be edited there; **Apply** puts it into the field, **Discard** leaves the field unchanged. Nothing is stored until the record is saved.
- If the model reports uncertainty, a notice appears above the form.
- Applied values are marked as AI-generated, see [Marking AI-generated field values](/katalon-docs/en/administration/audit-log/#marking-ai-generated-field-values).
- Catalogers, editors, and administrators can create AI suggestions; viewers cannot.

---

## Validation regex for text fields

For fields of type `text`, a regular expression can be set as a validation rule. On data entry, the entered value is checked against this expression.

The expression is stored in `settings.validation_regex`:

```json
{"validation_regex": "^\\d{4}$"}
```

**Useful examples:**

| Use case | Expression |
|---|---|
| Four-digit year | `^\d{4}$` |
| ISBN-13 | `^97[89]-[0-9]{10}$` |
| ISSN | `^\d{4}-\d{3}[\dX]$` |
| DOI | `^10\.\d{4,}/.+$` |
| GND ID (numeric) | `^\d{8,10}[\dX]$` |

In the admin UI, there is an input field for the regex directly in the field form (only visible when `field_type = text`).

---

## Type validation and data integrity

:::note[Available from version 1.34.0]
When saving a record, Katalon strictly validates all metadata server-side against the field types declared in the schema:

- **Numbers (`number`):** Only genuine numbers (integers or floating-point numbers, or `null`) are accepted; strings are rejected.
- **Booleans (`boolean`):** Require genuine booleans (`true`/`false` or `null`).
- **Dates (`date`):** Checked as ISO 8601 dates (year, year-month or day; negative years for BCE). Optionally with uncertainty `~` (circa), `?` (uncertain) or `~?` (both), and as a range `START/END` with open ends.
- **Geo-coordinates (`geo`):** Validated against valid coordinate values or GeoJSON structures.
- **Vocabularies (`vocab`, `vocab_free`):** Referenced term IDs are checked for existence in the database. Historical values from terms deleted later are tolerated when updating existing records.
- **Groups (`group`):** All sub-fields of a group are type-checked recursively.
:::

---


## Configuring vocabulary fields

To link a `vocab` field to a vocabulary:

1. Make sure the desired vocabulary exists under **Configuration → Vocabularies**.
2. Copy the vocabulary's UUID (visible in the detail view).
3. Create or edit the field, choose field type `Vocabulary`.
4. Enter the UUID in the `settings.vocabulary_id` field.

When creating via schema import: insert the UUID in `settings.vocabulary_id` (see example above).

Without `vocabulary_id`, the field shows an empty selection list during data entry.
