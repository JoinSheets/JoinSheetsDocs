+++
title = "Technical Decisions"
weight = 2
description = "How JoinSheets is built: technical requirements and constraints, the module map, loading data with no network, the manifest and source-file contracts, the store and render cycle, row batching, the crash watchdog."
+++

[Functional Requirements](../functional-requirements/) answers the
question of *what* JoinSheets does. This page is about how, and with
what tools and technologies, JoinSheets actually implements that
functionality, plus the technical requirements and constraints that
shaped the architecture behind it.

This is also where you'll find what's nowhere else in the documentation:
the exact **data contracts** the app expects from a source provider.
Without data, the project has no purpose, which is why it gets its own,
most detailed section.

## Technical requirements

JoinSheets was built as part of another, larger project, under a fairly
strict set of requirements that largely shaped both the app's
architectural landscape and its technology stack.

- **Cross-platform.** The app's users need to be able to work with it
  under both Windows and Linux. The answer was building a web app and
  picking JavaScript as the main language. One option this leaves open
  is running JoinSheets as a mobile app.
- **Network security.** The app must not open network ports or accept
  inbound or outbound requests from the outside network. JoinSheets is
  built for local file-based work in a closed network, and keeps
  functioning in an isolated network, with no network path out at all.
- **Local-only operation.** The app has no backend and no server-side
  part; all the work happens client-side, on the browser engine. Data
  access goes through `file://` -- everything the app works with is
  just files in a particular format, either supplied externally or
  imported using the app's own functionality.
- **Easy to install.** JoinSheets is one fully static site, equivalent
  to an ordinary folder of files, running with no install, no server
  process, no build step before launch. It's enough to copy the app's
  folder, or hand it to a colleague, with data already imported into it
  and settings already set.
- **No dependencies.** The app ships as its own complete set of files,
  with nothing that needs to be pulled in or downloaded from the network
  to make it run. The only requirement is any modern browser on the
  user's machine.

Each of these requirements has a direct, checkable consequence in the
code -- listed side by side below:

| Requirement | What follows from it in the code |
|---|---|
| No network | data loads via `<script>` injection, not `fetch()` -- `fetch()` is blocked under `file://` (`effects.js`) |
| No backend | state lives in `sessionStorage`/`localStorage`, the result leaves as a file via `Blob` + `<a download>` (`effects.js`) |
| No build step | modules are wired together by `<script>` tag order in `index.html`, with no bundler and no ES modules |
| No dependencies | Excel export is its own SpreadsheetML generator (`export.js`), formulas are its own parser (`formula.js`), the DOM uses its own `el()` helper (`util.js`) |
| A static folder | the data directory is just `data/` next to `index.html`; it's excluded from version control in the repository (`.gitignore`) |

{{% tip %}}
**The one compromise.** A single external dependency,
[SheetJS](https://sheetjs.com/) (`xlsx.full.min.js`, Community Edition),
used by the optional [JoinSheetsImport](https://github.com/JoinSheets/JoinSheetsImport)
converter to read `.xlsx` files and turn them into the app's internal
data format. The dependency is vendored into the repository at a fixed
version, under its own license file
(`import/vendor/SHEETJS-LICENSE`), and is never pulled from a CDN or any
other external resource -- there's nothing to reach out to, at build time
or at run time, including to update it.

Under especially strict requirements, this dependency can be dropped
entirely too -- this degrades the app gracefully, costing it only the
`.xlsx` import, without stopping it from working. The degradation
mechanism is literal: the converter is wired in as an optional git
submodule, `import/`, and if it isn't initialized, the two `<script
src="import/...">` tags in `index.html` simply don't find their files.
One `<script>` tag failing to load doesn't stop the others, and
`view-build.js` checks for `window.DS_APP.importXlsx` before rendering --
no converter, no **Import from Excel** button. Data export is
implemented independently and keeps working either way.
{{% /tip %}}

For the external system the app was originally written for, that system
was also the main producer of the data files, already delivered in the
required format. The ability to import tabular data from external files
was added later, to cover quick one-off tasks, and is optional. If
needed, writing a converter to import data from any other tabular
format isn't hard -- everything it needs to do is described below, in
the section on data-structure requirements.

## Module map

Having no build step means the only mechanism linking modules together
is the order of `<script>` tags in `index.html`. Each module is a small
UMD-style IIFE: under Node it hands itself off via `module.exports` (for
unit tests), and in the browser it attaches its functions to one
shared, flat namespace, `window.DS_APP`. So "importing" between modules
in the browser just means reading that same object: `store.js`'s
factory, for instance, takes `root.DS_APP` as an argument four times,
once for each of its formal dependencies.

This implies a strict rule: a module has to be loaded **after** every
module whose functions it captures into local variables at startup. The
diagram below is the actual dependency graph, in exactly the order the
modules are listed in `index.html`.

{{< mermaid >}}
flowchart TB
  UTIL("util.js") --> DATA("dataset.js")
  FORM("formula.js") --> ENT("entities.js")
  DATA --> STORE("store.js")
  ENT --> STORE
  EFF("effects.js") --> STORE
  EFF --> VC("view-common.js")
  DATA --> VC
  STORE --> VB("view-build.js")
  DATA --> VB
  ENT --> VB
  VC --> VB
  STORE --> VE("view-entities.js")
  ENT --> VE
  FORM --> VE
  VC --> VE
  DATA --> VT("view-table.js")
  ENT --> VT
  VC --> VT
  STORE --> MAIN("main.js")
  EXP("export.js") --> MAIN
  THEME("theme.js") --> MAIN
  VB --> MAIN
  VE --> MAIN
  VT --> MAIN
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  class UTIL,DATA,FORM,ENT,STORE,EFF,VC,VB,VE,VT,MAIN,EXP,THEME stage
{{< /mermaid >}}

To keep the diagram readable, two modules that almost everything uses
aren't shown on it: `util.js` (the lowest layer -- helpers and the
`el()` hyperscript, with no dependencies of its own) and `i18n.js`
(dictionaries plus `t()`/`setLocale()`, needed by the entire view layer
and `main.js`). Two more modules deliberately depend on nothing:
`export.js` (just string transforms) and `theme.js` (the theme
registry).

This same diagram shows three structural properties worth calling out:

- **No cycles.** `entities.js` depends on `formula.js`, not the other
  way around -- which is exactly why `formula.js` has its own minimal
  `toNumber`/comparison, instead of sharing `entities.js::parseNum`:
  sharing it would create a cycle.
- **`main.js` loads last** and ties everything together: building the
  dataset, creating the store, the render cycle, the bootstrap. It's the
  only module that needs all the others.
- **Back-references to `main.js` are lazy.** `view-build.js` and
  `view-table.js` call `buildDataset`/`store`/`exportXls`, which are
  published on `window.DS_APP` only by `main.js` -- that is, after
  these very modules have already loaded. They reach them through
  `window.DS_APP` at the moment of a click, rather than capturing them
  into a local variable at startup: by the time the user can click
  anything, every script has already run.

## How data gets into the app

Under `file://`, `fetch()` and `XMLHttpRequest` against local files are
blocked by browser policy. So data in JoinSheets isn't JSON that the app
reads -- it's **JavaScript files that the app executes**: each one
attaches itself to a namespace set up in advance. `index.html` creates
that namespace in a single line before any module loads
(`window.DS = { sources: {} }`), and `effects.js` knows how to inject a
`<script>` and wait for it to load, wrapped in a `Promise`.

{{< mermaid >}}
flowchart TB
  H("index.html creates window.DS") --> B("main.js initialBoot")
  B -- loadManifest data --> M("window.DS_MANIFEST")
  B -- manifest not found --> S("fall back to sample-data")
  S --> M
  M --> FR("manifest.imports.js and fragments")
  FR --> MM("mergeManifests on read")
  MM --> ST("Store state: manifest and dataDir")
  B --> BP("base.js -- window.DS_BASE_PRESET")
  BP --> P("Default preset")
  ST --> BD("buildDataset")
  P --> BD
  BD -- loadSourceScript per source --> SRC("window.DS.sources")
  SRC --> COL("Only the needed columns' getters get called")
  COL --> J("Joins, conditions, typing, coalesce, formulas")
  J --> DS("Dataset in the store")
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  classDef io fill:#6e6e73,stroke:#141010,stroke-width:2px,color:#ffffff
  class B,M,S,FR,MM,ST,BP,P,BD,COL,J,DS stage
  class H,SRC io
{{< /mermaid >}}

A few details of this flow worth knowing:

- **The data directory looks for itself.** The first automatic boot
  tries `data/`, and only falls back to `sample-data/` -- the demo
  dataset shipped with the app -- if `data/manifest.js` isn't found at
  all. Importantly, the fallback triggers only on "the file doesn't
  exist," not on "the file exists but is empty": real data that happens
  to be empty right now isn't an error, and it would be wrong to swap in
  the demo instead.
- **The "Refresh manifest" button is different.** An explicit user
  action (changing the path or re-reading the manifest) never falls
  back to demo data: if there's nothing at the given path, the source
  list simply ends up empty, and the Data screen shows that as-is.
- **A source load counts as successful based on more than `onload`.**
  `loadSourceScript` only resolves if, after the script loads, a key
  with the source's name has actually appeared in `window.DS.sources`. A
  file that loaded but wrote nothing into itself is an error, not an
  empty source.
- **Sources load in parallel; manifest fragments load in sequence.**
  Sources run through `Promise.allSettled`, and any failures are listed
  in a single error message. Manifest fragments, on the other hand,
  load strictly one after another: they all write into the same
  temporary variable, `window.DS_MANIFEST_FRAGMENT`, and loading them in
  parallel would turn that into a race.

{{% tip %}}
**A security consequence worth stating plainly.** Since source files are
executable JavaScript, not data, the data directory needs to be just as
trusted as the app's own folder: opening `index.html` against someone
else's unverified `data/` is the same as running someone else's script.
This is a deliberate price for working without a server under `file://`.

Note the contrast with presets: a preset is plain JSON, and the formulas
inside it are evaluated by the project's own parser and **not** executed
as JavaScript (see [Functional Requirements](../functional-requirements/)).
That's precisely because presets are what users exchange with each
other, while sources come from the data provider.
{{% /tip %}}

## Data structure requirements

This is the actual contract between JoinSheets and the data provider. It
has two mandatory parts -- the manifest and the source files -- and two
optional ones: manifest fragments and the default preset.

{{< mermaid >}}
flowchart LR
  MF("manifest.js -- source catalog") --> A("Data screen -- sources, fields, freshness")
  MI("manifest.imports.js -- fragment index") --> MF2("Manifest fragments")
  MF2 --> A
  BP("base.js -- default preset") --> A
  A -- user's selection --> L("Loading the selected sources")
  L --> SF("Source file -- meta and columns")
  SF --> T("Table")
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  classDef io fill:#6e6e73,stroke:#141010,stroke-width:2px,color:#ffffff
  class MF2,A,L,T stage
  class MF,MI,BP,SF io
{{< /mermaid >}}

### The manifest: `data/manifest.js`

The manifest is an index and catalog: it describes what the user has
available before even a single source has been loaded. Thanks to it,
the Data screen can show source names, their descriptions, row counts,
field lists, field types, and a freshness flag, without reading the
actual data.

The file must declare a global variable, `window.DS_MANIFEST`:

| Field | Required | Purpose |
|---|---|---|
| `sources` | **yes** | An array of source descriptions. Manifest merging reaches straight into this array, so a manifest without it won't be read at all -- an empty array is fine, a missing field isn't. |
| `generated_at` | no | When the manifest was generated. Informational only, not read by the app. |
| `db_max_cnt` | no | The provider's global database state counter. Informational only: the app checks freshness **per source**, not against this value. |

Each entry in `sources` describes one source:

| Field | Required | Purpose and where it's used |
|---|---|---|
| `name` | **yes** | The source's identity. It's how the source is looked up in the manifest (`manifestSource`), how a preset refers to it (`query.sources` keys), and the basis of `Source.Field`-style column names. |
| `file` | **yes** | The source file's name inside the data directory -- exactly what `loadSourceScript` injects as `<directory>/<file>`. |
| `key` | **yes** | The source's key field. It's included in the selectable field list (marked "key") and available for configuring joins. |
| `labels` | **yes** | An array of the source's remaining fields. The Data screen builds the field list from it -- without this array, the source's field list can't be built at all. |
| `label_types` | no | A `{ field: type }` map -- the default type for each field; valid values are `text`, `number`, `date`, `bool`. A field not listed here gets type `text`. |
| `description` | no | The source's description, shown above it on the Data screen. |
| `as_of` | no | The data's freshness timestamp (Unix time in seconds). Shown next to the row count; shows as `--` in the interface when absent. |
| `rows` | no | Row count -- **informational only**, for display before the file loads. The app doesn't take the actual row count from here, see below. |
| `gen_max_cnt` | no | The counter value the source file was generated at. |
| `db_max_cnt` | no | The counter current in the provider's database at the time the manifest was built. |
| `generated_at` | no | When the source file was generated. Informational only, not read by the app. |

**The `gen_max_cnt`/`db_max_cnt` pair is the freshness mechanism
itself.** There's exactly one check, and it fits on one line:
`db_max_cnt > gen_max_cnt`. The idea is straightforward: if the
provider's database counter has already moved past the one the file was
generated at, new data has arrived since generation, and the file is
due for a rebuild. The Data screen shows such a source a "stale" badge
with a tooltip showing both numbers; everything else gets a "fresh"
badge. If either field is missing, or both are, the comparison reads as
false and the source is treated as fresh -- meaning a provider that
doesn't support this mechanism simply doesn't get a staleness flag,
rather than breaking the interface.

### The source file: `data/<file>`

A source file has to attach itself to `window.DS.sources` under its own
name. Its structure has two parts: `meta` and `columns`.

```js
window.DS = window.DS || { sources: {} };
window.DS.sources["CRM"] = {
  meta: { /* source description */ },
  columns: { /* one function per field */ }
};
```

Inside `meta`, the app reads exactly two fields:

| `meta` field | Required | Purpose |
|---|---|---|
| `key` | **yes** (practically) | The key field. If it's missing, `"id"` is substituted -- so a source without `meta.key` will look for a column named `id`. |
| `labels` | **yes** | An array of the remaining fields. Together with `key`, it defines which fields can even be requested from this source: the user's selection from the preset is intersected with this list. |

The other fields a real provider puts into `meta` (`name`, `as_of`,
`generated_at`, `gen_max_cnt`, `include_archive`, `rows`) aren't read by
the app at all: they duplicate the manifest and exist for the file's own
self-description. This matters for anyone writing a converter: the
manifest is the single source of truth for the interface, while `meta`
is responsible for the data-reading contract.

{{% tip %}}
**`manifest.key` and `meta.key` have to match.** The app reads them in
different places, for different purposes: from the manifest, when it
draws the field list and the dropdowns for joins; from `meta`, when it
actually assembles rows while building the dataset. If they diverge, the
user ends up configuring a join on one field while rows get assembled
on another. This is the data provider's responsibility -- the app
doesn't check for this mismatch.
{{% /tip %}}

### The lazy columnar format

`columns` isn't an array of rows, it's an object where **every field
maps to a function that returns that field's values for every row**:

```js
window.DS = window.DS || { sources: {} };
window.DS.sources["CRM"] = {
  meta: { name: "CRM", key: "customer_id", labels: ["email", "phone"] },
  columns: {
    "customer_id": function () { return ["101", "102", "103"]; },
    "email":       function () { return ["alice@example.com", "bob@example.com", "carol@example.com"]; },
    "phone":       function () { return ["+7-900-000-0001", undefined, null]; }
  }
};
```

The rules of this format:

- **Positional alignment.** Row `i` of a source is the values at index
  `i` across every column at once. There's no row identifier other than
  position in this format, and matching columns up by position is the
  provider's responsibility.
- **The key column sets the row count.** The app counts it as the
  length of the array the key's getter returns -- not from `meta.rows`
  and not from the longest column. A column shorter than the key
  column simply ends up unfilled past its own length.
- **`undefined` and `null` are different things.** `undefined` at a
  position means that row never had this field at all (the equivalent
  of a missing key in a row-based format) -- the app doesn't put it into
  the row. `null` means the value was explicitly deleted (`DELETE`) -- it
  makes it all the way to the table and shows as `∅`. The difference
  matters when sources are combined, and the format has to preserve it.
- **A getter isn't always called.** The app only calls the functions for
  columns it actually needs: the key, plus whatever fields the user has
  checked.

That last point is the whole reason the format looks like this, instead
of a plain array of objects. The engine (V8) compiles a function's body
lazily -- on first call. Until a getter is called, its body stays as
source text, and the giant array literal inside it never materializes
into objects in memory. The practical consequence runs exactly opposite
to the intuition about "a big file": by narrowing the field selection on
the Data screen, you can work with data that wouldn't fit into the
browser's memory all at once -- an unselected field isn't just hidden,
it costs nothing at all.

### Manifest fragments: `manifest.imports.js`

An optional mechanism for when some sources are produced not by the main
pipeline, but by something else -- an import converter, for instance.
It's built out of three files:

1. `manifest.imports.js` declares `window.DS_MANIFEST_IMPORTS` -- an
   array of fragment file names.
2. Each file in that list declares `window.DS_MANIFEST_FRAGMENT` -- an
   object with a single field, `sources`, in the same shape as the main
   manifest.
3. The app loads them one after another and merges them into the main
   manifest **at read time** -- no producer ever edits another's file.

A missing index or a missing fragment isn't an error, it's simply
skipped. A source name colliding between the main manifest and a
fragment (or between two fragments), on the other hand, is a **hard
error**: the app shows a message listing the conflicting names, instead
of silently preferring one description over the other.

These exact three files are what the
[JoinSheetsImport](https://github.com/JoinSheets/JoinSheetsImport)
converter generates: a source file in the format described above, a
manifest fragment for it, and an updated fragment index. The user drops
them into their data directory and clicks **Refresh manifest**.

### The default preset: `data/base.js`

Also an optional file: it declares `window.DS_BASE_PRESET` -- plain
data, not code, in the same format a preset is downloaded and loaded
through the interface. This is the view the user sees on first opening
the app, and what the **Reset to base** button returns to. No file, no
error: the app falls back to an empty preset. What goes into a preset,
and how it's normalized on load, is covered in
[Functional Requirements](../functional-requirements/).

### What happens when the contract is broken

The guiding principle here: an error in the data should lead to an
incomplete result or a clear message, never to a broken app:

| Violation | App behavior |
|---|---|
| `data/manifest.js` is missing | On the first automatic boot -- falls back to `sample-data/`; on an explicit directory change -- an empty source list, with no error message. |
| The manifest exists but has no `sources` field | The manifest won't be read at all: merging reaches directly into this array. An empty array is a valid value, a missing field isn't. |
| A source file isn't found, or didn't write itself into `window.DS.sources` | The build stops with a "Failed to load sources: ..." message (listing every failure), and the user stays on the Data screen. |
| A source name is declared twice (manifest and a fragment) | A conflict message listing the names; neither description silently wins. |
| No `meta.key` | `"id"` is substituted. |
| No getter for the key column | The source's row count is zero: it joins in empty. |
| No getter for a selected field | The field reads as an empty array: the column exists in the result, but has no values. |
| A field is selected in the preset but missing from `meta.labels` | Dropped: only what the source declared can be requested. |
| No `label_types`, or the field isn't in it | The field's type is `text`. |
| No `gen_max_cnt`/`db_max_cnt` | The source is treated as fresh. |
| No `as_of` | Shows as `--` in the interface. |

A mismatch between a saved preset and the data deserves its own mention:
if a saved preset refers to sources that aren't in the current manifest
(the data directory changed during the tab's lifetime), the app doesn't
show a load error -- it silently falls back to the directory's preset
(`base.js`) or an empty one.

## State: a single store, domain reducers

All of the app's state lives in a single store (`store.js`) with a
single reducer. The store itself is tiny: `createStore(reducer, initial)`
holds the current state, computes a new one on `dispatch`, and notifies
its subscribers; there's exactly one subscriber, `main.js`'s `render`
function.

{{< mermaid >}}
flowchart LR
  UI("Handler in the view layer") -- dispatch --> R("reducer")
  R --> S("New state")
  S --> SUB("render subscriber")
  SUB --> DOM("DOM via util.js's el")
  SUB -- side effects --> EFF("effects.js -- storage, prefs, download")
  DOM --> UI
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  classDef io fill:#6e6e73,stroke:#141010,stroke-width:2px,color:#ffffff
  class UI,R,S,SUB stage
  class DOM,EFF io
{{< /mermaid >}}

The reducer is split into domain reducers by action prefix: `preset/*`,
`build/*`, `group/*`, `table/*`, `sort/*`, `quick/*`, `adv/*`, and a
field list reducer. The top level itself handles a few actions that
don't belong to any domain (loading the manifest, routing, the
visibility of the Export/Filter/Settings panels, theme, language), and
offers everything else to the domains in turn.

The sign that "a domain recognized this action" here isn't a returned
flag, it's **the state having changed by reference**: if a domain
returns the same object back, the action wasn't its, and it moves on to
the next one. This only works because the reducers are disciplined about
immutability -- no `case` ever edits state in place, every one builds a
new object via `Object.assign` or `setIn`. So immutability here isn't
just a style choice: the action-routing mechanism itself depends on it.

The render cycle isn't naive either. `render` redraws the header and
body only when it actually needs to: the route changed, a new dataset
build appeared, or one of the panels above the table opened or closed.
The signal for "a new build" is comparing the dataset **by reference**,
not by its shape: `build/success` always creates a new object, even if
the set of columns and the row count haven't changed.

## Rendering large tables

A table with a few thousand rows means a few thousand DOM nodes, and
creating those nodes -- not walking the data itself -- turns out to be
the expensive part. There's no virtual DOM in the app, and pulling in a
library just for this was ruled out, so the problem is solved directly,
in two steps:

1. **Data first, nothing else.** Walking the rows, grouping, and
   computing aggregates all happen in full, with no batching, producing
   a list of row descriptors -- plain objects, not a single DOM node.
   This is cheap.
2. **Then materialization, in chunks.** Only the first chunk --
   `ROW_RENDER_BATCH`, i.e. 1000 rows -- gets turned into DOM right
   away. The rest arrive on scroll: a handler on the table's container
   watches how much is left, and once less than one screen's worth
   remains, materializes the next chunk into a `DocumentFragment` and
   appends it to `<tbody>`. The "one screen left" threshold is chosen
   so the user never sees emptiness, even on a sharp wheel scroll or a
   dragged scrollbar.

A key detail: loading on scroll deliberately **bypasses
`store.dispatch`** -- it doesn't touch state and doesn't trigger
`render`. Otherwise every scroll event would run the entire view
pipeline (the advanced filter, sorting, grouping) and rebuild the whole
table, which would defeat the point of batching in the first place. The
count of rows rendered so far lives in a closure inside the grid's
render function, not in the store.

This same decision brings along one subtlety that had to be handled
separately: a column search can land on a row that hasn't been
materialized yet. So alongside the batching there's a function that,
given a row index, materializes everything up to and including it,
before scrolling to the row that was found.

The 1000-row figure itself was picked as a reasonable compromise,
without any performance measurements behind it.

## The crash watchdog

The most likely failure mode for an app with no backend is the browser
running out of memory on a large dataset. In that case the browser
restarts the tab; the tab reads the saved preset, builds the same
dataset again, and crashes again. To keep that cycle from repeating
forever, the app carries a watchdog flag.

{{< mermaid >}}
flowchart TB
  A("Tab starts") --> B{"renderWatchdog flag raised"}
  B -- no --> C("Apply the saved preset")
  B -- yes --> D("Apply an empty preset and show a message")
  D --> E("Saved preset recoverable -- open it manually on the Data screen")
  C --> F("buildDataset raises the flag")
  F --> G("Render the Table screen")
  G --> H{"Two frames confirmed"}
  H -- yes --> I("Flag cleared")
  H -- "no -- tab restarted" --> A
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  class A,B,C,D,E,F,G,H,I stage
{{< /mermaid >}}

Here's how it works:

- **The flag goes up before the heavy work.** `buildDataset` raises it
  before loading sources, before any `dispatch` at all -- memory can
  run out before any rendering even happens. It's also raised again on
  every render of the Table screen: sorting, filtering, or grouping also
  rebuild the table's whole DOM, carrying the same risk as the first
  build.
- **It only comes down after a confirmed frame.** Not at the end of the
  render function, but inside a nested `requestAnimationFrame` -- two
  frames later. The reason is specific: running out of memory usually
  doesn't happen while JavaScript is executing, it happens during the
  following layout-and-paint pass over a huge DOM, once the render
  function has already returned control. An explicit build error
  (unrelated to memory) clears the flag right away -- there won't be any
  heavy rendering, the attempt is over.
- **It's checked on startup.** If the flag is still raised when a tab
  starts, the previous attempt never reached a confirmed frame. In that
  case a guaranteed-empty preset is applied -- empty specifically, not
  the directory's preset: `base.js` might be the very same heavy dataset
  -- and a clear explanation of what happened is shown.
- **The saved preset isn't lost in the process.** A subtlety: rendering
  unconditionally overwrites the saved preset with the current one,
  which at this point has just overwritten it with the empty one. So
  after the dispatch, the original value is put back in place: deciding
  "don't apply it automatically" shouldn't mean "forget it" -- otherwise
  the whole point of the hint to "open it manually on the Data screen"
  is lost.

This scenario is covered by a test: the smoke test can run in a
`--simulate-crash` mode that simulates a tab with the flag raised and a
"poisoned" preset, and checks both the fallback and that the preset
survives -- see [Testing](../testing/).

## Syncing settings between tabs

The app uses two storages, and the choice between them was made
deliberately in each case:

| Storage | What it holds | Why that one |
|---|---|---|
| `sessionStorage` | The current preset, the watchdog flag, the number of values shown in the quick filter | Scoped to a single tab. This lets two tabs hold two different presets, and keeps a saved heavy preset from causing an endless restart loop across the entire `file://` origin. |
| `localStorage` | Theme and interface language | This isn't data-work state, it's "how the user likes the app to look." A new tab should open with the same choice as the others. |

The second one leads to live syncing between tabs. The browser fires a
`storage` event in **every other** already-open tab of the same origin
when one of them writes to `localStorage` (never in the tab that made
the change -- it already applied it to itself). The app listens for this
event and, on receiving a new theme or language value, dispatches it
into **that tab's own store**, rather than editing the DOM directly.

That's exactly why the result stays consistent and free: the change
goes through the normal "action -- reducer -- render" cycle, so the tab
not only changes its theme or language, but also redraws the Settings
panel, if it happens to be open there too. Switching the theme or
language in one tab applies immediately across every open one. An
unrecognized value isn't dangerous: both the theme and the locale fall
back to their defaults when applied.

## Themes and localization

Both mechanisms are built on the same principle -- a registry plus one
point of application -- but solve the problem in slightly different
ways.

**Themes.** A theme is just a CSS file that defines a set of custom
properties under `:root` (`--bg`, `--accent`, `--border`, and around a
dozen and a half others). `styles.css` itself doesn't contain a single
color: every rule in it reads `var(--...)`. So switching the theme is
one operation: swapping the `href` of the single `<link
id="theme-style">` tag. Adding a new theme comes down to "drop a new
file into `themes/` and add one entry to the registry" -- no other code
needs to change. The registry currently holds four themes: `compose`
(the default, matching the organization site's look), `auto` (follows
the system setting), `light`, and `dark`.

A separate technical detail: the registry has a cache-busting constant
appended to the CSS link. GitHub Pages serves these files with
`max-age=600` at a path that, by itself, doesn't change between edits,
so after a style change the browser or a CDN-edge cache can keep serving
a stale copy for a while. The constant needs to be bumped on every edit
to `styles.css` or any theme file -- and the same number has to be
updated by hand in `index.html`, which, being plain HTML, can't read the
constant itself.

**Localization.** Here, swapping a single file isn't enough: a language
change requires rebuilding every text node. So localization has no
"apply once" step -- `main.js` calls `setLocale` unconditionally at the
start of **every** render, before the view layer builds anything, and
the regular render cycle does the rest on its own.

Both dictionaries (English and Russian) ship together and load always:
nothing can be loaded on demand under `file://`, and two flat tables of
strings are small enough to keep both in memory. Keys are named by
screen or area (`footer.path`, `error.noSourceSelected`,
`formulaError.unknownFunction`), not by the English text -- so a wording
tweak on one side can't silently desync the languages or break a
dictionary lookup. Looking up a value goes through a chain with two
fallbacks: the current language, then English, then the key itself. A
missing translation for an existing key shows meaningful English text; a
key that's missing entirely shows its own raw identifier right in the
interface: noticeable, but not fatal.

An important architectural consequence: the "pure" modules (`dataset.js`,
`entities.js`) remain entirely unaware of localization. Their
enumerations of operators, join types, and aggregate functions still
carry their own English identifier-label pairs, and the view layer maps
each identifier to a dictionary key. That's why these modules keep being
tested with no notion of the current language at all. For the same
reason, build errors and formula errors travel through the app as a
"key plus parameters" pair, not a ready-made string, and only get
translated at the very top, in the view layer.

## Code style

The project is written in a functional style. The pure-function modules
(`dataset.js`, `entities.js`, `formula.js`, `export.js`, `store.js`)
never touch the DOM or a browser API, and never mutate -- the reducer,
as noted above, builds a new state for every action rather than
patching the old one.

Anything that needs a real browser is deliberately gathered into its own
side-effect layer, `effects.js`: `<script>` injection for loading
sources, the manifest, and fragments, exporting a file via `Blob`,
reading a file, reading the clipboard, and two storages wrapped in
`try`/`catch`. This module depends on nothing and never mixes with the
logic. A storage failure (a private window, site data disabled) doesn't
cause an error here: reads and writes happen "best effort."

Choosing vanilla JavaScript follows directly from two requirements at
once: no external dependencies, and no build step. Combined with the
app's relative simplicity, that's what led to writing a few small
hand-rolled wheels even where proven, time-tested solutions already
exist: the `el()` hyperscript instead of a templating engine, its own
store instead of a library, its own formula parser instead of `eval`,
its own SpreadsheetML generator instead of an export library.

This split isn't just a style choice: as a side effect, it's also what
makes it possible to cleanly cover this, the riskiest layer of logic,
with `node:test` unit tests.

## Testing and releases

The split between pure modules and the effects layer has a direct
continuation in the testing setup: unit tests cover the pure modules,
and a separate smoke test runs a real bootstrap (the same `<script>`
sequence as `index.html`, with real demo data) inside a minimal homemade
DOM stub, with no `jsdom` and no npm dependencies. It catches what the
unit tests structurally can't see: a forgotten export, the wrong
`<script>` order, a broken lazy cross-module reference -- exactly the
kinds of failures that follow from the module-linking scheme described
above.

One detail of the test runner belongs here, among the technical
decisions: `run_tests.sh` runs an explicit list of files, not a
recursive auto-search. The reason is architectural -- the optional
`import/` submodule is its own repository with its own test suite, and
an auto-search would sweep those into this run too. Two repositories
shouldn't mix their test runs.

The details live on their own pages and aren't duplicated here:

- [Testing](../testing/) -- the kinds of tests, what each one covers,
  what to do before a pull request;
- [Releases](../releases/) -- branches, release cadence, versioning,
  release contents, and the nightly build.
