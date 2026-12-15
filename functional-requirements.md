+++
title = "Functional Requirements"
weight = 1
description = "What JoinSheets does: joining flat tables by key, slicing data, typing, collision resolution, formulas, table operations, and saved view presets."
+++

JoinSheets began as part of a larger data-management project -- a BI
platform that pulls together data from different sources. The app's
original purpose was to give that platform's users a convenient interface
for looking at the same shared dataset from different angles -- each user
with their own slice. Over time JoinSheets was split off into its own
product, implementing the functionality of a table-view builder on top of
flat tables.

Today JoinSheets is a self-contained, standalone product: it can be used
as a plain table editor in the browser. Where it originated, it still
works alongside the original pipeline.

This page answers the question of *what* the app does. For how, and with
what technologies, that's actually implemented, see
[Technical Decisions](../technical-decisions/).

JoinSheets offers the following data-handling functionality:

- importing and exporting tabular data in the most common formats
  (`.xlsx` for import, Excel and CSV for export),
- joining tables by key (left/right/inner/full join),
- slicing data: field selection, row filter conditions,
- building user-defined views (a table builder),
- data normalization (parsing values into a single consistent type and
  format),
- resolving collisions that arise when combining data from several
  sources,
- formula support for building computed fields,
- the core table operations (grouping, sorting, search, filtering),
- saving and reusing view settings.

Each of these is covered in its own section below. It's worth starting
with the big picture -- how they all fit into one continuous workflow.

## The end-to-end data cycle

JoinSheets covers one continuous end-to-end data cycle (ETL): data comes
into the app, gets transformed into the shape the user wants, and leaves
again in a familiar tabular format. Three screens of the app correspond
to this cycle, switched between with buttons in the main menu: Data,
Fields, and Table.

{{< mermaid >}}
flowchart TB
  A1("Source 1") --> J
  A2("Source 2") --> J
  A3("Source N") --> J
  J("Joins by key") --> C1("Row filter conditions")
  C1 --> R("Dataset")
  R --> E("Computing fields -- type, coalesce, formula")
  E --> C2("Field conditions")
  C2 --> V("Finished view")
  V --> O("Search, sort, group, filter")
  O --> X("Export to Excel or CSV")
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  classDef io fill:#6e6e73,stroke:#141010,stroke-width:2px,color:#ffffff
  class J,C1,R,E,C2,V,O stage
  class A1,A2,A3,X io
{{< /mermaid >}}

Every arrow on this diagram is its own, independent step, and none of
them is mandatory: the app stays useful with just a single source and no
joins, no formulas, and no filter conditions. But together these steps
form a strict order that matters, because it determines *what* a given
setting actually works on:

1. **Data screen (Extract).** Which sources are involved, which of their
   fields are needed, how the sources are joined by key, and which rows
   are selected. This screen's result is the dataset: a flat table of
   raw, not-yet-processed values.
2. **Fields screen (Transform).** Which columns end up in the result and
   how each one is computed: pass a source field through as-is, coalesce
   several fields from different sources into one by weight, or compute
   it with a formula. This is also where each field's type is set, along
   with the rules for parsing its values, and a second pass of
   conditions -- this time on the computed fields.
3. **Table screen (Load).** The finished result, with the familiar table
   operations working on it -- search, sort, group, filter -- and from
   which the export to Excel or CSV is made.

The order of these steps is what sets JoinSheets apart from an ordinary
table editor. A condition on the Data screen narrows the selection
*before* fields are computed, so it works against the source's raw
values; a condition on the Fields screen applies *after*, and works
against already typed, coalesced, or computed values. These are two
different tools with different results, not a duplicate of the same
setting.

{{% tip %}}
**Flat tables as the app's unit of work.** JoinSheets works with tables
that have no nested or hierarchical data model -- just rows and columns,
with the first row as the table's header. Sources, the intermediate
dataset, and the finished view are all the same shape, which lets you
work with the data using the same familiar table techniques at every
step.
{{% /tip %}}

## Importing and exporting data

### Loading data

Data enters JoinSheets as flat tables, by one of two paths.

**Ready-made sources via a manifest.** The main path, the one the app
was originally built around: an external pipeline publishes source files
and a manifest file describing them, in a data directory next to the
app. The manifest is a file-based contract: for each source, it reports
its name, file, key field, the list of available fields and their
types, row count, the data's freshness timestamp, and a description.
That's why the Data screen can show the user what's available before
even a single source has been loaded: source names, their descriptions,
row counts, a freshness flag. The **Refresh manifest** button re-reads
it at the given path -- new sources are picked up without reloading the
page, and the same button switches to a different data directory.

**Direct `.xlsx` import.** A second path, added later, for working with
Excel files. The import is handled by the optional
[JoinSheetsImport](https://github.com/JoinSheets/JoinSheetsImport)
converter: it parses a flat table out of an `.xlsx` file into
JoinSheets' source format and generates a manifest fragment for it --
from there on, such a source is no different from one that came from
the pipeline. The converter ships as a separate module, which is
exactly why it's optional: without it, the app only loses the **Import
from Excel** button, it doesn't stop working.

{{% tip %}}
**What happens to the source files.** Short answer: nothing! JoinSheets
doesn't write a single byte into them -- it only reads them. Everything
the user configures and changes lives separately, in the preset (see
below), and never touches the source. Corrupting the data through a
view's display settings in JoinSheets is impossible by design.
{{% /tip %}}

### Exporting data

The user gets the result back in a familiar tabular format:

- **Excel** -- a SpreadsheetML workbook (`.xls` extension) that opens in
  desktop Microsoft Excel and in LibreOffice without any additional
  libraries or converters. The header is bold, word wrap is turned on in
  cells, and column widths carry over from the table in the proportions
  the user set on screen. Every value is exported as text --
  deliberately: otherwise the office suite would "fix" `007` into `7`,
  and `99.00` into `99`, on opening the file.
- **CSV** -- plain comma-separated text, with quotes, commas, and line
  breaks inside values escaped.

In both cases the file name is generated automatically and includes the
export's date and time down to the microsecond
(`export_2026-11-16_14-30-05_123000.xls`), so that several exports in a
row don't overwrite each other in the downloads folder.

An important detail: the export captures *all* of the table's state at
the moment the button is clicked -- the advanced filter, sorting, hidden
fields, hidden empty columns, and column widths. What goes into the file
is exactly what the user sees on screen, not the whole underlying
dataset.

The workflow isn't tied to JoinSheets itself: the data can be taken
elsewhere and the work continued in any other tool.

## Joining tables

This is the task JoinSheets originally exists for. It was built for
users without deep SQL or data-analysis skills: a visual join setup
between tables replaces a SQL query or a per-row VLOOKUP-style formula.

Part of this can be solved in Excel too -- with the Power Query add-in,
for instance -- but it isn't available to every user and isn't installed
everywhere. JoinSheets gives the same result without extra add-ins: a
join between several flat tables by key is configured visually, without
complex formulas or language constructs.

### How a join is built

Sources are added to the selection one at a time. The first source
selected is the base one: it goes into the result in full. Each
subsequent source attaches not to some arbitrary neighbor, but to the
set of rows accumulated so far -- the same way `JOIN`s chain together in
SQL: the left-hand side of a join can be any source included earlier,
not necessarily the one right before it.

{{< mermaid >}}
flowchart LR
  B("CRM -- base source") --> J1("Accumulated set")
  E("ERP") -- by key --> J1
  J1 --> J2("Accumulated set")
  F("Third source") -- by key --> J2
  J2 --> D("Dataset")
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  classDef io fill:#6e6e73,stroke:#141010,stroke-width:2px,color:#ffffff
  class J1,J2,D stage
  class B,E,F io
{{< /mermaid >}}

For each join, the user specifies three things: which previously
included source to join against, which field on each side, and which
join type to use. The type determines what happens to rows that don't
match:

| Join type | What stays in the result |
|---|---|
| **LEFT** | All rows of the left-hand side. Where no match was found on the right, the right source's fields stay empty. |
| **RIGHT** | All rows of the right-hand source. Left-hand rows with no match are dropped. |
| **INNER** | Only rows matched on both sides. |
| **FULL** | All rows from both sides -- matched and unmatched from either one. |

Once there's more than one source, columns in the result get qualified
names like `Source.Field` -- otherwise two sources with an `email` field
would produce two indistinguishable columns. With a single source, names
stay short, as in the original.

A source's key field is a selectable field like any other: it's always
used for matching, but it only appears in the result as a column if the
user has checked it.

{{% tip %}}
**Matching is by key, not a Cartesian product.** The right-hand source's
rows are indexed by the string value of its join field, one record per
key: if the right-hand source has two rows with the same key, the last
one wins, rather than producing two result rows. This is a deliberate
simplification of a full relational `JOIN`, in favor of a predictable
result and a predictable table size: JoinSheets' sources are flat
exports where the key is normally unique, and a user who doesn't work
with SQL isn't likely to expect the result to suddenly have more rows
than either source did.
{{% /tip %}}

## Slicing data

A joined table is almost never needed in full. A slice answers two
questions: which fields are actually involved, and which rows stay.

**Selecting fields.** On the Data screen, each checked source expands
into a list of its fields, and the user checks only the ones that
matter. This isn't cosmetic: a field that isn't selected isn't just
hidden -- it's never even read from the source file. There's a direct,
practical consequence: by narrowing the field selection, you can build a
table out of data that wouldn't fit into the browser's memory all at
once (see [Technical Decisions](../technical-decisions/) for the
mechanics behind this).

**Row filter conditions.** A condition is a triple of "field, operator,
value". Fourteen operators are available, covering text, numeric, and
presence checks:

| Group | Operators |
|---|---|
| Text | contains, doesn't contain, equals, doesn't equal, starts with, ends with |
| List-based | in list, not in list -- the value is given as a list, one per line or comma-separated |
| Numeric | `>`, `>=`, `<`, `<=` |
| Presence check | empty, not empty |

Conditions apply in order and combine with AND: a row stays in the
selection if it satisfies every condition at once. The value for
list-based operators can be pasted in from the clipboard as a whole --
handy when a list of IDs comes from another document.

As mentioned above, there are two sets of conditions, working at
different stages:

- **Conditions on the Data screen** apply right after joins, against the
  sources' raw fields, *before* fields are computed. This is the main
  tool for narrowing volume: anything filtered out here doesn't go any
  further down the pipeline at all.
- **Conditions on the Fields screen** are a second pass, against the
  names of already computed fields. Here you can filter on the result
  of a coalesce or a formula -- that is, on a value that doesn't exist in
  any source at all. A field marked hidden in the table is still
  available to these conditions -- a common pattern is to compute a
  helper flag with a formula, filter rows on it, and not show the flag
  itself in the result.

{{% tip %}}
**A stale condition doesn't break the build.** If a condition refers to
a column that's no longer in the current selection -- the field was
unchecked, the source was removed, the entity was renamed -- it's simply
skipped. The alternative (treating such a condition as unsatisfiable)
would silently zero out the entire selection, and the user would see an
empty table with no explanation.
{{% /tip %}}

## Building user-defined views

The table builder is the app's central idea. The same shared dataset
means different things to different people: a manager wants contacts
and statuses, a warehouse wants stock and prices, someone else wants a
summary by group. JoinSheets lets each person assemble their own view:
their own set of fields and column order, their own joins between
sources, their own filter conditions, and their own collision-resolution
rules -- all on top of the same underlying dataset.

{{< mermaid >}}
flowchart TB
  D("Shared source set") --> P1("Sales preset")
  D --> P2("Inventory preset")
  D --> P3("Summary preset")
  P1 --> V1("Contacts and statuses")
  P2 --> V2("Prices and stock")
  P3 --> V3("Grouped totals")
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  class D,P1,P2,P3,V1,V2,V3 stage
{{< /mermaid >}}

The main requirement for this functionality is flexible, **declarative**
view configuration: the ability to save it, load it again, hand it to
another user, switch between several such configurations, or reuse one
as the basis for a new view. A view's settings (a preset) describe the
desired result, not a sequence of operations performed on the data.

Declarative, because the user never changes the source data itself, only
describes what the result should look like: which fields go into the
view, how collisions between sources are resolved, which joins and
filter conditions apply. The intended view is rebuilt from scratch every
time it's built -- the original sources stay untouched the whole time.

### A field as the unit of a view

A row in the field list on the Fields screen is one column of the
result. The order of the rows sets the column order, and each field is
configured independently: its own name, its own data type, its own
calculation method. There are three calculation methods:

- **field** -- take a joined source field as-is, renaming and typing it
  if needed;
- **coalesce** -- combine several fields from different sources into one
  column, by priority weight (next section);
- **formula** -- compute a value from a custom expression (the formulas
  section below).

Each field also has its own column name (names are automatically
disambiguated if the user gives two fields the same one), display
settings -- width, alignment, font size -- and a "hide in table" flag,
which keeps the field computed and available to conditions but removes
it from the table and from the export.

If the user hasn't configured any fields, the view doesn't stay empty:
the table shows every selected field as-is, with the types declared in
the source's manifest. Field configuration is a refinement of a sensible
default, not a required step.

## Data normalization

Before data can be compared, aggregated, or used in formulas, it needs
to be brought to a single consistent type. This is exactly the case
where source data is rarely tidy: one source writes a date as
`2026-01-15`, another as `15.01.2026`, a third hands it over as the
number `46037`, because inside Excel a date *is* a number. As long as
these values stay text, they can't be compared or sorted as dates.

JoinSheets supports the four types that actually show up in a table, and
parses every field's values according to its type's rules, in sequence.

**Number.** The grouping separator is dropped, and whichever of `.` or
`,` appears last is treated as the decimal point -- so `1 234.56`,
`1,234.56`, and `99.00` all parse correctly the same way. Spaces inside
a number, including non-breaking ones, are ignored. If a source is known
to always use one particular notation, the decimal separator can be set
explicitly -- a period or a comma -- instead of relying on
autodetection.

**Date.** In "auto" mode, the parser recognizes ISO (`2026-01-15`,
including with a time component), `DD.MM.YYYY`, `MM/DD/YYYY` (with a
sensible swap if the first number is greater than twelve), a Unix
timestamp in seconds or milliseconds, and Excel's numeric date. "Excel"
mode is numeric-Excel-date only, for sources where a five-digit number
must never be read any other way. Instead of autodetection, an explicit
pattern can be given out of the tokens `YYYY MM DD HH mm ss`, with any
separators. The *output* format -- how the date looks in the table and
in the export -- is configured separately. All date parsing and output
runs in UTC, so the result doesn't depend on the time zone of the
machine the app is open on.

**Boolean.** The list of "true" tokens is configurable per source;
`true`, `1`, `yes`, `y`, `+` by default. The "false" tokens are fixed:
`false`, `0`, `no`, `n`, `-`.

**Text.** The value stays unchanged. This is the default fallback type
-- for anything that shouldn't be parsed as a number, date, or boolean.

### What happens to values that fail to parse

Nothing is lost and nothing breaks. A value that couldn't be parsed gets
two fates at once: it stays visible in the table, as-is, as its original
text -- and at the same time gets flagged as unrecognized. The flagged
cell is highlighted, and its tooltip reports which type it was being
parsed as (`not recognized as "number"`). In sorting and aggregation,
such a value behaves as empty: it doesn't skew a sum, and it doesn't end
up in the middle of a sorted column because of some coincidental
character match.

A separate distinction is made between an empty value and one deleted at
the source: the former is simply an empty cell, the latter displays as
`∅` with a tooltip reading "deleted (DELETE)". The difference between
"there was never any data" and "there was data and it got deleted"
matters when combining sources, so it's preserved all the way through to
the table.

## Collision resolution

When the same field comes from more than one source, something has to
decide which value wins -- not row by row, by hand, but with one rule at
the level of the whole field. In JoinSheets this is a separate
calculation method, **coalesce**: the user lists the inputs (fields from
different sources to combine into one column) and assigns each one a
trust weight.

{{< mermaid >}}
flowchart LR
  I1("CRM.email -- weight 0.9") --> R{"Coalesce"}
  I2("ERP.email -- weight 0.5") --> R
  I3("Import.email -- weight 0.2") --> R
  R --> O("Email column")
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  classDef io fill:#6e6e73,stroke:#141010,stroke-width:2px,color:#ffffff
  class R,O stage
  class I1,I2,I3 io
{{< /mermaid >}}

The rule is simple and predictable: inputs are walked in order of
decreasing weight, and the first *filled* value wins. Not whatever
happened to come first in join order, and not whatever matched some
date. If an input's weight isn't set, it's treated as `0.5` -- the
midpoint of the scale. On a tie, the order the inputs are listed in, top
to bottom, wins, so the outcome is always defined, even if the user
never set any weights at all.

A separate toggle decides what happens with a deleted value (`DELETE`)
coming from a higher-weight source: by default, it wins -- treated as a
deliberate "there's no value here" that doesn't yield to a value from a
less trusted source. Switching the toggle off flips that: the
resolution falls through to the next input on the list instead.

**Why weights.** Source priority is knowledge about the sources
themselves, not about the data: a user typically knows for a fact that
phone numbers in the CRM are more current than in an ERP export, and
that's knowledge that's convenient to express once, at the field level,
rather than work out row by row.

## Formulas and computed fields

For fields that don't exist directly in any source, JoinSheets has its
own formula language. A formula field is configured the same way as a
coalesce: the inputs are listed first, then an expression over them is
written.

**Variables.** A field's inputs get letters in listing order -- `A`,
`B`, `C`, then `AA`, `AB`, and so on, the same scheme spreadsheet
editors use to number columns. Besides letters, any joined field can be
referred to directly, bypassing the input list, with `[Source.Field]`
notation.

**Operations.** Arithmetic (`+`, `-`, `*`, `/`), unary minus, comparisons
(`==`, `!=`, `<`, `<=`, `>`, `>=`), parentheses for grouping, quoted
string literals. A condition can be written two equivalent ways: the
`IF(condition, then, else)` function, or the ternary operator
`condition ? then : else`.

**Functions.**

| Function | What it does |
|---|---|
| `SUM`, `AVG`, `MIN`, `MAX` | Sum, average, minimum, maximum over the arguments. Non-numeric and missing arguments are skipped, not treated as zero. |
| `CONCAT` | Joins the arguments into one string, skipping empty ones. |
| `FIRST_NONEMPTY` | The first non-empty argument, in order. |
| `COUNT_NONEMPTY` | The count of non-empty arguments. |

A few examples of what this looks like in practice:

```text
A * B                                  price times quantity
A - B                                  difference between two fields
IF(A > 100, "large", "regular")        category by threshold
FIRST_NONEMPTY(A, B, C)                first filled value of three contacts
CONCAT(A, " ", B)                      joining a first and last name
[CRM.price] * 1.2                      a direct reference to a source field
```

The language is deliberately modest, and just as deliberately safe. This
is **not** `eval`, and it doesn't execute arbitrary JavaScript: a
formula is parsed by the project's own tokenizer and parser into an
expression tree, which is then evaluated by its own evaluator. The
reason is direct: a preset with a formula in it is a plain file that
users exchange with each other, and the ability to execute arbitrary
code from a file a colleague sent would be an unacceptable security
hole. So the language has nothing beyond what's listed above: no browser
access, no network access, no ability to write anything.

An error in a formula doesn't break anything: the user sees a clear
message about exactly what's wrong -- "unknown function", "unterminated
string", "unexpected character" -- with the position in the expression,
and the field itself is simply left unfilled. Error messages are
translated right along with the rest of the interface.

## Core table operations

Everything above describes *building* the table. What follows is working
with the built result, and here JoinSheets offers the usual minimum of a
table editor. Importantly, these operations apply on top of an
already-assembled view and don't rebuild the dataset: joins, typing, and
formulas aren't recomputed on a sort or a group-by.

**Column search.** The search icon in a column header opens an input
field: typing and pressing Enter jumps to the next row below containing
the typed text, wrapping back to the top of the table once it reaches
the end. This is navigation, not filtering -- the other rows stay put.

**Quick column filter.** A second icon in the same header adds a
"contains" condition to the column. Below the input, a list of the
column's first unique values is shown so you don't have to type a value
by hand; how many values to show is configurable in the same place
(zero turns the list off).

**Advanced filter.** A panel above the table with the full set of
conditions -- the same fourteen operators as during the build -- but with
one key difference: here you can choose AND or OR between conditions.
Conditions joined by AND form a group; groups are joined by OR, meaning
a row passes the filter if it satisfies at least one group in full.
Column quick filters and the advanced panel are the same underlying set
of conditions, just seen from two different sides: anything added
through an icon is visible and editable in the panel.

**Sorting.** Multi-level: levels apply by priority, like `ORDER BY` on
several columns, each with its own direction. Sorting works on the typed
value, not the on-screen text: numbers compare as numbers, dates as
points in time, and empty or unrecognized values always sink to the
bottom, regardless of direction. Sorting is stable -- rows equal at
every level keep their original relative order. A third icon in the
column header cycles its sort: ascending, descending, unsorted.

**Grouping.** Also multi-level and nested: groups can be expanded and
collapsed one at a time or all at once, with the row count shown next to
each group's header. Each grouping level has its own summary row, with
aggregates added for selected fields -- sum, average, minimum, maximum,
count of non-empty values. The available functions depend on the
field's type: all five for numeric fields, minimum/maximum/count for
dates (an average date doesn't make sense), sum (a count of "true"s) and
count for booleans. If an aggregate can't be computed from a group's
values, the cell stays empty rather than showing zero or an error.
Grouping inherits the current sort, so the row order within a group
matches whatever sorting the user set.

**Column styling and management.** A column's width can be dragged from
its header's edge, and a double-click resets it to its original value. A
separate toggle hides columns that are entirely empty in the current
selection. Column widths are saved in the preset and carried over into
the Excel export.

**Status bar.** The bottom bar always shows what the user is working
with: the data path, the preset's name, the sources involved, the data's
freshness timestamp, and the column and row counts -- both shown after
filters and in the dataset overall.

{{% tip %}}
**What persists and what doesn't.** Sorting, grouping, and the advanced
filter are temporary layers on top of the selection: they live only as
long as the table stays open, and reset when it's rebuilt. This is a
deliberate split: a preset describes the *data* -- which sources,
fields, and calculation rules make up the view -- not how the user
happens to be looking at it right this minute.
{{% /tip %}}

## Saving and reusing settings

A view's entire configuration is a preset: a file with a declarative
description of the desired result. A preset includes:

- a name and description (the description shows as the heading on the
  Table screen),
- the selected sources and each one's selected fields,
- joins between sources: sides, join fields, and join type,
- row filter conditions -- both sets, on raw fields and on computed
  ones,
- the full list of view fields: names, types, parsing rules, display
  settings, calculation method, coalesce inputs with their weights,
  formula text,
- column widths,
- the data freshness timestamp the slice was built against.

There are four ways to work with presets:

1. **Autosave.** The current settings are saved automatically as the
   tab's default preset, so an accidental page reload doesn't undo the
   work done so far.
2. **Download preset.** A separate file that can be shared with a
   colleague or kept as a saved view.
3. **Load preset.** Open a previously saved file -- your own or someone
   else's -- and get exactly the same view back, provided sources with
   the same names are available.
4. **Reset to base.** Go back to the preset shipped with the data, and
   start configuring from scratch.

{{% tip %}}
**A preset doesn't contain any data.** It carries only a description of
how the result should be assembled. That's why a preset file stays tiny
no matter the table's size, it's safe to pass around and store, and the
view is rebuilt from scratch from the untouched sources every time -- on
current data, not a snapshot taken at some point in the past. The same
property is what makes a preset reusable: a summary configured once
applies to the next batch of data with no extra work.
{{% /tip %}}

A preset that comes from an older version of the app, or was hand-edited,
doesn't have to be perfect: it's normalized on load -- unknown values are
replaced with sensible defaults, joins are reconciled with the current
source order, and unfillable fields are dropped. A corrupted or stale
preset leads to an incomplete view, not a broken app.

## Interface

The app's interface is available in two languages, English and Russian:
every screen, button, tooltip, and error message is translated,
including formula-parsing errors. The language is switched in Settings
(the gear icon in the top-right corner, the Language section) and
applies immediately across every open tab of the app. The theme and the
app's current version are shown in the same place.

The app's interface language and this documentation's language are
unrelated to each other -- two independent settings.
