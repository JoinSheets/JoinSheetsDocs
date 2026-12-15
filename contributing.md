+++
title = "Contributing"
weight = 5
description = "How to contribute to the project: for users and for developers."
+++

JoinSheets is in an active phase of development, and we're genuinely
grateful for any engagement -- whether that's a suggestion for
improvement, a pull request, feedback on any platform, or a star on
GitHub.

## For users

Active work is going into usability and the interface, and we try to
base changes on real user experience. The best contribution from a user
is an issue: report a problem, or suggest an improvement. Don't forget to
include the app's version -- you can see it in Settings (the gear icon
in the app's main window).

## For developers

Pull requests are welcome, but open an issue first and get feedback
before making a change. Known issues and planned directions are also
published there -- check first, the work you have in mind might already
be underway. Either way, reaching the development team through any
available channel before making a change is good practice.

{{< mermaid >}}
flowchart LR
  I("Issue") --> B("Short-lived branch off develop")
  B --> P("Pull request into develop")
  P --> Rv("Feedback, revisions")
  Rv --> Me("Merge")
  Me --> C("Issue closed")
  classDef stage fill:#f2f5f7,stroke:#141010,stroke-width:2px,color:#141010
  class I,B,P,Rv,Me,C stage
{{< /mermaid >}}

This is the general case, not a hard rule without exceptions -- small
fixes can go in without a separate issue too.

Priority directions for the current period are listed in the changelog:
see the "Planned next" section of
[CHANGELOG.md](https://github.com/JoinSheets/JoinSheets/blob/main/CHANGELOG.md).

Read through the documentation to understand the project's specifics:
some design decisions can look odd at first glance without understanding
the context of how they came about.

Try to follow the project's established approach to branching, change
workflow, testing, and git-flow:

- `main` is always clean and holds the current release -- with no
  dev-only artifacts.
- Development happens on `develop`; larger changes and bug fixes get
  their own branch off it.
- Open the pull request against `develop`.
- Run the existing tests before that. Don't forget to add unit tests for
  what you changed.

See [Releases](../releases/), [Testing](../testing/), and the rest of
the [documentation](../) for more on branch structure, the project's
git-flow, its testing setup, and how releases ship.

## Join in

We want to grow -- both as the team building JoinSheets and as the
community using it. Join in, write in, send feedback on how the app
works for you. Some small issues are deliberately left open rather than
closed quickly, in the hope of attracting new contributors to the
project -- look for ones labeled **good first issue**.

{{% tip %}}
**Want to dig deeper into the code?** If you want to do more than just
fix a line -- really understand how JoinSheets is built under the hood,
and pick up new skills and technologies along the way -- we've put
together a learning course, **"Boosting JS Project Performance with
Rust"**, built on the project's own codebase: theory, a line-by-line
code walkthrough, browser developer tools, and a parallel bonus track
rewriting code in Rust/WASM. The course is open to everyone, no
restrictions:
[joinsheets.github.io/JoinSheetsRoast/](https://joinsheets.github.io/JoinSheetsRoast/).
{{% /tip %}}
