+++
title = "Releases"
weight = 4
description = "JoinSheets' release policy: branches, release cadence, versioning, release contents, hotfixes, and the nightly build."
+++

This section describes the core principles behind JoinSheets' release
policy and the workflow for shipping a new release.

## Development phase

The project is currently in beta: the core functionality is already
settled, and work now is about polishing individual pieces based on
what early users run into.

During alpha, changes in the project landed fast and somewhat
chaotically, as new ideas or different ways to implement a feature came
up, and releases were spontaneous -- driven by how fast development was
moving and how much had changed.

The beta phase means small, incremental changes -- mostly aimed at
UI/UX polish and improving the user experience, occasionally a new
feature or an improvement to an existing one, with no sharp
architectural jumps.

## Branches

Moving into beta required splitting branches apart, separating the
actual result of development (the code users get) from the artifacts of
the process itself (scripts, tests, experimental, unstable, and
unfinished work).

{{< mermaid >}}
flowchart LR
  F("Short-lived branch") --> D("develop")
  D -- release --> M("main")
  M -- version tag + GitHub Release --> R("Release")
  M -- hotfix --> M
  M -- port the hotfix --> D
  D -- manually --> N("/nightly-demo/")
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  classDef io fill:#6e6e73,stroke:#141010,stroke-width:2px,color:#ffffff
  class F,D,M stage
  class R,N io
{{< /mermaid >}}

The project uses the following branches:

- `develop` -- the day-to-day work branch, where every change lands
  before a release.
- `main` -- a clean branch holding only the current release, with no
  test suites or developer-only scripts. Only the product itself and the
  material needed to demonstrate it live here.
- Larger changes land on `develop` through their own short-lived
  branches first; this isn't a hard rule without exceptions, but the
  default behavior.
- Small changes and hotfixes go in directly, so the development tree
  doesn't grow more than it needs to.

So a release is `develop` merged into `main`, with development artifacts
(tests, the test runner, and so on) deliberately left out of that merge.

## Release cadence

Moving into beta made the project's changes more predictable and
smaller in scope, and work on it more orderly. Even though small
improvements happen almost continuously, shipping every one of them as
its own release would be excessive.

At the project's current pace, a two-week interval works well. That's
enough time to accumulate changes worth a version bump, and it also
roughly matches the length of a standard two-week sprint, which is
usually enough to develop one or two new features.

Releases ship roughly every two weeks, on the 1st and the 15th of each
month.

## Workflow

JoinSheets is a small app with no build step and no external
dependencies: there's no bundler, no build step, and no elaborate CI
pipeline. Shipping a release is mostly a manual process.

A change only ships in a release once the full test suite -- unit tests
and the smoke test, see [Testing](../testing/) -- has been run and
passes.

The release process includes:

- running the full test suite,
- preparing the release artifacts,
- merging the changes into the `main` branch,
- tagging the release commit on the main branch with its version
  number,
- releasing it on GitHub Releases,
- updating the JoinSheets organization's GitHub Pages site.

## Release contents

Every release commit on `main` adds one archive
(`JoinSheets-<version>.tar.gz`) at the repository root -- a snapshot of
the release's production files (code + demo data, no tests, no
submodule content). The previous version's archive isn't kept around --
its version history can be found by its tag and on the GitHub Release
page.

The same archive is also published as an asset on that version's
[GitHub Release](https://github.com/JoinSheets/JoinSheets/releases)
page, alongside a description of the changes.

{{% tip %}}
**While the project is in beta, releases are marked `prerelease: true`.**
There's no API stability yet -- the direction of development, and even
the preset's structure, can still change between releases.
{{% /tip %}}

The actual list of changes for each release, plus the plan for the next
one, is in
[CHANGELOG.md](https://github.com/JoinSheets/JoinSheets/blob/main/CHANGELOG.md).

## Versioning

- Releases are tagged on a specific commit on `main` (the tag name is
  the version itself, e.g. `0.2.0b1`).
- JoinSheets is currently in **beta**: version numbers continue the
  same scheme used during the alpha phase, just with a `b` instead of
  an `a`: `0.1.0b1`, `0.2.0b1`, and so on.

## Hotfixes

A small, low-risk, purely visual or behavioral fix found shortly after a
release doesn't have to wait for the next scheduled one -- it can go
directly onto `main` and get ported to `develop` right away, so it isn't
lost (or reintroduced) the next time `develop` merges in. This is a
judgment call, made case by case. Anything that touches more than a few
lines, or needs real testing, waits for the release instead.

## Nightly build

At any given moment, two versions of the app exist side by side: the
latest official release, available on the `main` branch and published
on the JoinSheets organization's page at
[joinsheets.github.io](https://joinsheets.github.io/), and the current
development version from `develop`, published at
[`/nightly-demo/`](https://joinsheets.github.io/nightly-demo/).

The development version can be unstable, but it's published on the
organization's site too, as the "nightly build". It isn't linked from
the site and is excluded from search-engine indexing via
`robots.txt` -- reachable only by its direct address.

The "nightly build" is published to GitHub Pages between releases, with
no fixed schedule. It isn't a release-prep step -- it's a day-to-day
development tool, triggered manually, whenever, release coming up or
not.
