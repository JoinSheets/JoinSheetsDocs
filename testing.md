+++
title = "Testing"
weight = 3
description = "The project's testing setup: unit tests, the smoke test, manual browser checks. How to make sure a change didn't break anything."
+++

This section describes the project's testing setup: the main kinds of
tests and what each one is responsible for. Before opening a pull
request, make sure your changes didn't break anything.

JoinSheets has no automated CI -- the full test suite is run by hand
before every release. Running it yourself before opening a pull request
is the minimum protection against a sudden break during a merge, or an
implicit conflict nobody noticed.

{{< mermaid >}}
flowchart TB
  U("Unit tests -- pure functions") --> S("Smoke test -- a real bootstrap in a DOM stub")
  S --> B("Manual browser check -- DOM/UI the stub can't see")
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  class U,S,B stage
{{< /mermaid >}}

The three layers don't replace each other, they cover different ground:
unit tests check logic quickly and precisely with no browser, the smoke
test checks that the modules actually wired up correctly, and the
browser catches what neither of the first two can simulate.

## Unit tests

Plain [`node:test`](https://nodejs.org/api/test.html) (Node's built-in
test runner, no test-framework dependency), under `tests/`. Run the
whole suite with:

```bash
./run_tests.sh
```

(a thin wrapper around `node --test tests/*.test.js` -- an explicit
file list, not a recursive search, so the optional `import/` submodule's
own tests don't get swept into this run, see
[Technical Decisions](../technical-decisions/)).

| File | Covers |
|---|---|
| `dataset.test.js` | Joining sources, selection conditions, the advanced filter, sorting. |
| `entities.test.js` | Parsing numbers/dates/booleans, typing, collision resolution -- the riskiest logic in the app: edge cases (Excel serial dates, ambiguous separators) are the easiest thing to break with an eyeballed change. |
| `export.test.js` | CSV/Excel export and export filename construction. |
| `formula.test.js` | The tokenizer/parser/evaluator behind formula fields. |
| `preset.test.js` | Preset normalization and the store's reducer -- by far the largest file, since most user actions are reducer cases. |

These are pure-function tests: no `document`, no `window`, nothing
DOM-related.

## Smoke test

A second, separate check: `tests/smoke/dom-smoke.js`. It actually runs
the `<script>` sequence from `index.html` -- a real bootstrap, real
`sample-data/` -- inside a minimal homemade DOM stub (no `jsdom`, no
npm dependencies; just enough of `document`/`window`/`sessionStorage`/
`requestAnimationFrame` for one pass from boot to the Table screen).

It catches what unit tests structurally can't see: a forgotten export,
the wrong `<script>` order in `index.html`, a broken lazy cross-module
reference. Run it with:

```bash
node tests/smoke/dom-smoke.js                   # a regular boot -> Table
node tests/smoke/dom-smoke.js --simulate-crash   # recovery from the crash watchdog
```

This kind of test isn't picked up by `node --test`/`run_tests.sh` -- the
filename doesn't match their auto-discovery pattern, so it has to be run
on its own.

{{% tip %}}
**This isn't a substitute for a real browser.** If a change touches a
DOM API the stub doesn't have -- a real `querySelector`, CSSOM,
`getBoundingClientRect`, an actual click -- the smoke test won't catch
that bug. Manual verification in a browser is still needed here.
{{% /tip %}}

Right now this kind of test covers one end-to-end scenario per screen;
broadening it to more test cases is planned.

## Before opening a PR

1. Run `./run_tests.sh` -- all tests passing is the minimum bar.
2. Run the smoke test in both modes (`node tests/smoke/dom-smoke.js`).
3. For anything touching the DOM/UI that the smoke test doesn't check,
   open `index.html` in a browser and verify it by hand.
4. Write tests for what changed. A fix with no regression test, or a
   new piece of logic with no coverage, is unfinished work --
   `preset.test.js` and `entities.test.js` are good examples of what
   thorough coverage looks like for reducer cases and parsing/typing
   edge cases, respectively.

## Tests and releases

The full suite -- both the unit tests and the smoke test in both
modes -- runs before every release and has to pass before a change
ships, see [Releases](../releases/).
