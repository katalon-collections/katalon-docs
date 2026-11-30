---
title: "Katalon: Metadata and Media Import"
---

## Purpose

Metadata import is used for bulk-creating records from tabular, XML-based, or field-based source data. Typical use cases:

- Migration from a legacy system (Excel lists, Access database CSV exports)
- Initial data entry of holdings from existing inventory tables
- Ingesting externally created metadata lists

The importer creates new records and can handle existing records according to the upsert strategy `skip`, `merge`, or `replace`.

The importer is available in the admin UI under **Importer**.

## Importing vocabularies

For controlled vocabularies, open the **Vocabularies** tab in the importer. First select the target vocabulary, then upload a CSV, TSV, or JSON file. For CSV and TSV, map the columns to **ID**, **Parent ID**, **Label**, or, for relation types, **Inverse direction**. A **dry run** shows the planned changes before the import writes them. Relation types are flat and have no parent ID.

Custom vocabulary fields (e.g. GND or Wikidata authority fields) appear in the mapping under **Vocabulary fields**. For authority fields the URL (e.g. `https://d-nb.info/gnd/4010427-8`) or the bare ID is enough; the URL must match the field's source. Separate several values of a repeatable field with `|` or `;`. Invalid values are reported per row by the dry run. JSON and SKOS imports do not fill these fields.

:::note[Available since version 1.51.0]
Vocabulary fields in CSV import.
:::

---

## Supported formats

| Property | Details |
|---|---|
| File formats | CSV, TSV, Excel (.xlsx), XML, MARC 21, PICA+, allegro-C (see [Field-based formats](#field-based-formats)) |
| Character encoding | UTF-8 (with or without BOM); Windows-1252 and ISO-8859-1 are detected, shown in the mapping step, and can be switched |
| Delimiter | Automatic detection: comma (`,`), semicolon (`;`), tab (`\t`), pipe (`\|`) |
| Header row | Required — the first row is interpreted as column names |
| Maximum total size | 500 MB per upload request (operator configuration `importer_max_upload_size_mb`); for multiple XML files, their sum counts |
| XML | Two-step flow: upload, then select the record element |

Delimiter detection analyzes the first 4 KB of the file and picks the most frequent character among the supported delimiters.

---

## Field-based formats

:::note[Available since version 1.53.0]
Import of MARC 21, PICA+, and allegro-C.
:::

| Format | Variants | Selector in mapping |
|---|---|---|
| MARC 21 | ISO 2709 (`.mrc`, `.marc`), MARCMaker (`.mrk`) | `001`, `245$a`, `LDR` |
| PICA+ | normalized, binary, import format, plain (`.pp`, `.pica`, `.plain`) | `003@$0`, `021A$a`, `209A/01$a` |
| allegro-C | base file (`.alg`), external file (`.adt`, `.cdt`) | `#00`, `#20`, `#245$a`; sub-records `1/#20` |

Katalon detects the format from the file content. MARCXML goes through the XML import.

- **Flow:** four steps, as for CSV. Each selector is a row in the mapping table; the sample value comes from the first record that contains the field.
- **Repeated fields** become multiple values. When you map subfields of one field to the subfields of a container (for example `700$a` and `700$4`), they stay together per field occurrence. This applies to subfields that occur at most once per field.
- **MARC meaning:** common selectors show their meaning in the mapping table, e.g. `245$a` “Title: main title” and `100$a` “Main entry: person: name”.
- **MARC indicators:** if a field carries differing indicators in the file, additional selectors such as `264_#1$c` appear (`#` stands for a blank).
- **allegro categories** appear under their number. Their meaning follows from your allegro database configuration. Sub-records belong to the main record and carry their level as a prefix.
- **allegro control characters** such as `¬` (non-sorting marker) can be removed with the `replace` transform. `.alg` files are read with three-character categories.
- **Character encoding:** MARC reads UTF-8 and MARC-8 (per leader). For PICA+ and allegro you can switch it in the mapping step, including DOS (CP437, CP850). Replace individual OstWest special characters with `replace`.
- **Broken records** stop the upload with a message naming the record number.
- Please export PICA data as PICA+.

---

## Step by step: Upload → Mapping → Dry Run → Import

### Step 1: Upload

1. At the top of the importer, select the **target type** (Objects, Entities, Places, Occurrences). This determines which fields are available in the mapping step.
2. Drag and drop the file into the upload area, or click to select it.
3. After upload, the importer shows: the number of detected rows, a list of column headers, and a preview of the first five rows.

#### Starting a new import

The importer remembers the mapping, options and fields to be created in the browser, even after a reload. **New import** next to the step indicator discards that state. From step 2 onward Katalon asks first, because the mapping and fields to be created are lost.

:::note[Available since version 1.47.0]
Previously the button only appeared after a finished import. Also, a field to be created could show up several times in the mapping dropdown after applying a mapping file repeatedly or after a reload; it now appears once, and "(new)" is shown only for a field that does not exist yet.
:::

If the upload fails:
- The file, or the combined size of the jointly selected files, exceeds 500 MB → split the upload
- Unsupported file format → use CSV, TSV, Excel, XML, MARC 21, PICA+, or allegro
- Umlauts look wrong → pick the right encoding under **Character encoding** in the mapping step, or save the file as UTF-8

### Step 2: Mapping

:::note[Available from version 1.49.0]
For CSV and TSV files the mapping step shows the **Character encoding** (UTF-8, Windows-1252 or ISO-8859-1) at the top, and whether it was detected automatically or changed by hand. If umlauts look wrong, switch the encoding: Katalon re-reads the file and resets the mapping, because the column names change. The dry run warns if replacement characters (�) remain in the data.
:::

Mapping determines which source selector corresponds to which Katalon field. For CSV and Excel, the selector is a column; for XML, it's an element path.

The mapping table shows:
- **Source selector**: column name or XML element path from the file
- **Example value**: content of the first data row in this column
- **Katalon field**: dropdown with all fields of the selected type

For each column, you can either choose a Katalon field or select **— ignore —**. Ignored columns are not imported.

Required fields are marked with a star (`*`) in the dropdown list.

Supported transformation steps per column:

- `split`
- `replace`
- `regex_extract`
- `trim`
- `vocab_map`
- `expression`

#### Saving and reusing mapping templates

A finished mapping can be saved in the database as a **template** and loaded again for a later import — useful for recurring import sources with a stable column layout (e.g. a collection management system that regularly delivers CSV exports).

- **Save template** opens a dialog with a name field; existing templates can be updated under the same name or saved as a new template.
- **Load template** lists saved templates for the currently selected target type.
- Dry run and import use exactly the visible mapping. Template columns that are missing in the uploaded file are left out. A new upload starts without a loaded template, so **Save template** creates a new one. (from version 1.52.0)
- Templates are bound to objects, entities, places, or occurrences; a saved mapping is also retrievable outside the admin UI via the REST API (`GET /v1/importer/mappings`).
- **Export profile** additionally downloads the current mapping as a JSON file, independent of any saved template.
- **Load mapping profile (file)** applies a previously exported JSON profile directly in the mapping step, including XML imports.

:::note[Available from version 1.50.0]
Loading a profile file works in the mapping step. Before, it was only reachable in the upload step and missing for XML imports.
:::

:::note[Available from version 1.31.0]
:::

#### Cookbook: common transformations

The preview in the transformation dialog shows the first three values after each saved step. Always run a dry run first.

| Task | Setting or expression | Example |
|---|---|---|
| Remove whitespace | `trim` | `  Peter Mueller  ` → `Peter Mueller` |
| Split into multiple values | `split`, delimiter `;` | `Red; Blue` → two values |
| Reverse name order | With `expression`, choose **Example: reverse "Last name, First name"** | `Mueller, Peter` → `Peter Mueller` |
| Add a prefix | Expression `Inventory-${value}` | `42` → `Inventory-42` |
| Normalize spelling | `vocab_map` | `DE` → `German` |

Expressions run server-side during import. The name template expects exactly one comma; values without a comma remain unchanged.

#### Importing several columns into one field

:::note[Available since version 1.47.0]
Several columns can be mapped to the same **repeatable** field, for example `Genre1`, `Genre2` and `Genre3` to a field `Genre`. The values are merged in column order; empty cells are skipped, and a value that appears more than once in the same row is kept only once.
:::

For fields that are not repeatable, a target stays reserved for a single column: the dropdown shows it as "(already assigned)" for other columns, and a new assignment replaces the previous one. Container fields behave like repeatable fields: the values of several columns become several entries.

For such a field the dry run counts empty values per row, not per column. It only reports the field as empty when all columns mapped to it are empty in that row.

#### Resolving relation and vocabulary text

:::note[Available from version 1.49.0]
Text in columns mapped to a relation field is linked to existing records.
:::

As soon as a column is mapped to a **relation field**, the **Relation fields** card appears above the mapping table. Each field has two settings:

- **Match**: *By ID number* (default) finds the target record by its ID number, for example `vgo_occ_x_00021` for a work. *By label* compares the text with the target record's title, for example a company name. Case and whitespace are ignored. If a label matches several records the row is rejected as ambiguous.
- **If the target is missing**: *Report the row as an error* (default) skips the row and names the missing value in the dry run. *Create the target as a draft* creates the target record with the text as its title; several rows with the same text share one new record.

The relation field needs a fixed relation type in the schema, otherwise the importer cannot create the link. Relation fields inside a container field are not resolved from text yet.

For **vocabulary fields**, a value is now also found by its label in any language, not only by the term code. "Windows 2000" therefore matches an existing term with that label and does not create a duplicate. The dry run resolves vocabularies and relations exactly like the import but creates nothing: it reports how many new terms and drafts would be created instead.

The ID column appears in the mapping table as **→ ID number (see above)**: it is assigned through the *ID number* card and changed there.

#### Creating new fields during import

**+ Field** next to a column creates a missing field directly; it is created during the import. If you choose the field type **Vocabulary**, Katalon creates a vocabulary with the same name (or reuses an existing one with that name) and links the field to it. The column values are created as terms; spellings that differ only in case or whitespace count as the same term.

:::note[Available since version 1.47.0]
Previously the field was created without a vocabulary, and every row with a value was rejected with "Vocabulary value must be an object {id, label}". A field created that way can be linked to a vocabulary afterwards in the schema editor; then repeat the import with the upsert strategy `skip` so only the missing records are created.
:::

The dialog offers the field types Text, Number, Date, Boolean, Vocabulary, Relation, URL, Rich text, Free vocabulary and Geo. A Geo column expects coordinates as `latitude, longitude` with a decimal point (e.g. `52.52, 13.405`). Invalid values are not imported and are reported as a warning in the dry run. Persistent identifiers (PID), authority data and groups cannot be created here: the system assigns PIDs, and groups and authority fields are created in the schema editor.

:::note[Available from version 1.47.0]
The types URL, Rich text, Free vocabulary and Geo.
:::

#### Importing places with a hierarchy

:::note[Available from version 1.50.0]
Places can form a hierarchy, for example country → state → district → place.
:::

Places have a **Parent place** field. Each level is a place record of its own. When importing places, the importer builds the hierarchy from a path in one column, for example `Germany>Mecklenburg-Vorpommern>Schwerin>Lankower See`:

1. Map the column to the **Title** target.
2. Below it, enter the character that separates the levels in **Path separator (optional)**, here `>`.

The last element is the place; everything before it is its parent places. Whitespace around the elements is removed. Missing levels are created as places of their own, with their path as ID number. A row without an ID number also gets its path as ID number. If the file has a row of its own for a level, that row is used and not created twice. An empty element (`A>>B`) is an error for that row. Without a path separator the value stays a single name; the importer never guesses whether a comma separates levels.

With the hierarchy you can later query all objects of an area: `/v1/objects?place_id=…` also finds objects linked to a sub-place. If you delete a place that has sub-places, Katalon asks whether to delete them as well or move them up one level.

#### Importing URL fields with labels

:::note[Available since version 1.52.0]
When mapping a column or XML element to a URL target field, you can pick a second source for its display label.
:::

As soon as a column or XML selector is mapped to a **URL** field (both at top level and as a subfield inside a container field), an additional dropdown appears directly below it:

- for CSV, TSV, and Excel files: **Label from column (optional)**
- for XML files: **Label from selector (optional)**

By default this is set to **– no label –**, storing only the URL. When you select a second column or selector, Katalon stores its values as the display label (`label`) alongside the URL:

- **Matching count:** Repeated URLs and labels are paired by position.
- **Single URL:** A single URL receives the first label from the selected source.
- **Multiple URLs with a different number of labels:** The labels stay empty so each URL receives only reliably matched text.

The chosen label source counts as actively used and is saved in **mapping templates** (**Save template**) as well as exported profile files (**Export profile**). If a loaded template references a label source that is absent in a later file, Katalon reports it as a missing selector and imports the URLs without labels.

In LIDO exports, a URL field outputs the URL as `lido:conceptID` and the label as `lido:term` (without a label, the URL appears in both elements); see [URL fields with labels](/katalon-docs/en/integration/export-mappings/#url-fields-with-labels).

#### Importing container fields

Container fields consist of repeatable entries with subfields. In the mapping dropdown, they appear as `Container → Subfield`, for example `Person → First name` and `Person → Last name`.

Assign source columns to the individual subfields. One container instance is created per import row:

| CSV column | Katalon field | Result |
|---|---|---|
| `firstname` | `Person → First name` | `{"person": [{"firstname": "Peter"}]}` |
| `lastname` | `Person → Last name` | `{"person": [{"firstname": "Peter", "lastname": "Mueller"}]}` |

Required subfields are checked by the dry run like other required fields. A single source column currently cannot be mapped to multiple subfields at once; split the data into separate columns beforehand instead.

Repeated XML subfields are merged positionally into multiple container instances. If the involved XML elements have different numbers of values, the dry run stops with an error instead of combining values incorrectly.

#### Auto-mapping

After upload, the importer attempts to automatically match columns, in the following priority:

1. **Exact:** The column name (after normalizing to lowercase and underscores) exactly matches the internal field name, or exactly matches a field's German label (case-insensitive).
2. **Synonym:** The column name appears in a fixed synonym list for common field names (e.g. `titel`, `objektbezeichnung` → `title`; `autor`, `urheber`, `künstler` → `creator`; `datum`, `jahr`, `datierung` → `date`).
3. **Fuzzy:** If no exact or synonym match remains, the importer searches for the most similar field (internal name or DE label) using Levenshtein distance.

Examples of automatic matching:

| CSV column | Matched to field | Via |
|---|---|---|
| `title` | Field with `name = "title"` | exact |
| `Titel` | Field with `label.de = "Titel"` | exact |
| `date-created` | Field with `name = "date_created"` (hyphen → underscore) | exact |
| `Autor` | Field with `name = "creator"` | synonym |
| `Titl` (typo) | Field with `name = "title"` | fuzzy |

Auto-mapping is a suggestion and can be corrected manually.

#### Media assignment for objects

For the **Objects** target type, a column or XML element containing image file names can additionally be selected. This media assignment is optional and not a metadata field. Repeated XML elements may contain multiple file names for the same object.

If the importer detects a matching selector such as `resourceID`, it shows a suggestion. The assignment is only applied once **use** is clicked or the selector is chosen in the selection field.

The image files are not uploaded yet. The metadata import initially only stores the assignment between object and file name. It is used later in the batch media import.

### Step 3: Dry run

The dry run checks the mapped data without saving anything.

**What is checked:**

| Check | Result on failure |
|---|---|
| Required fields mapped | Notice (warning) — not necessarily an error per row |
| Required field in a mapped column is empty | Error for the affected row |
| Row has no fields after mapping | Error — row is skipped |
| Selected media selector is missing | Error for the import |
| A file name belongs to multiple records | Error for the affected rows |

**Dry run output:**

- **Total rows**: total number of data rows in the file
- **Valid**: number of rows without errors
- **Errors**: number of rows with errors, with a detail table (row number + error message)
- **Notices**: warnings that don't necessarily mean an import error (e.g. unmapped required fields)
- **Preview**: the first five records in mapped form
- **Media assignment**: number of records with media, detected file names, records without file names, and conflicts

Rows with errors are skipped during the actual import. Only valid rows are imported.

The import button is only active if at least one valid row exists.

### Step 4: Import

The import starts a background process (Celery task). The admin UI shows the running status and updates automatically (polling every 1.5 seconds).

Possible states:
- **Running…** — the task is queued or in progress
- **Completed** — shows the number of created records and any errors
- **Failed** — shows the task's error message

Once finished, the person who started the import additionally receives an email with the summarized results, provided the operator has configured email sending.

Depending on the import option, the run may publish new records afterward.

If a media assignment was selected, the task stores the detected file names for newly created and updated objects. With the `skip` upsert strategy, existing metadata remains unchanged; media assignments are still added to the existing object. The result states the number of newly saved media references.

After the import: **New Import** resets the wizard.

### Uploading images afterward

After a metadata import with media assignment, **Upload Media** leads directly to the batch media import. Alternatively, the **Media** tab can be opened.

1. Select an image folder or a ZIP archive.
2. Start the batch import.
3. Katalon compares the file names with the stored media references and attaches the images to the matching objects.

Case and Unicode spelling are normalized for comparison. Folder components from the source file are not used for comparison. A file name must be uniquely assigned to one object within the import. Ambiguous or duplicate uploaded file names are reported and not automatically linked.

A CSV or TSV file remains available as a manual fallback. It uses the columns `filename` or `dateiname`, `object_id` or `objekt_id`, and optionally `media_type` or `medientyp`. Explicit CSV assignments take precedence; files not listed in the CSV can still be assigned via stored references or the legacy UUID convention.

A faulty mapping file stops the run: no images are imported, and Katalon does not automatically fall back to assignment via stored references or UUIDs. The reported mapping errors must be fixed first.

---

## What gets imported

New records are created with **status `draft`** by default. They are not visible in the public portal and can be published manually after review, or go live immediately after import via `auto_publish`.

Every field value is stored as a simple text value:
```json
{"title": [{"value": "Street in Marrakesh"}]}
```

`vocab_map` and other transformation steps can be used to normalize values before import.

---

## Column mapping — technical details

The mapping is a JSON structure of the form:

```json
{
  "Column name in CSV": "internal_field_name",
  "Titel": "title",
  "Datum": "date_created"
}
```

Columns mapped to an empty string, or not appearing in the mapping, are ignored.

---

## Limitations

| Limitation | Details |
|---|---|
| Supported metadata formats | CSV, TSV, Excel (.xlsx), XML, MARC 21, PICA+, and allegro-C. |
| Max. 500 MB per upload request | Operator configuration `importer_max_upload_size_mb`, default 500 MB. For multiple XML files, their combined size must not exceed the limit. |
| Image files in a separate step | The assignment can be prepared during metadata import; the files are then uploaded in the Media tab. |
| Existing records | `skip`, `merge`, and `replace` are supported. With `skip`, media references can be added without changing metadata. |
| Status is always `draft` | New records start as `draft` by default, but can be published via `auto_publish`. |
| Relation fields | Text is linked to existing records by ID number or label, and missing targets can be created as drafts (see "Resolving relation and vocabulary text"). Not supported: relation fields inside container fields and fields without a fixed relation type. |
