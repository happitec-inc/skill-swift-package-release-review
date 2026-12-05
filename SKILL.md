---
name: swift-package-release-review
description: Use when a Swift package is about to be released publicly, made open source, flipped from private to public, or tagged 1.0, or when reviewing or preparing a package's public API, access control, documentation or versioning before a release. Also use when a reviewer or skeptic needs criteria for "is this Swift package ready to release".
---

# Swift package release review

Criteria and checks for releasing a Swift package publicly. Two readers: a **reviewer** (a skeptic judging readiness) and a **builder** (fixing a package before release). Both use the same rules.

**The rule under all of it: judge the package as an outside user meets it.** An outside user has a plain `import`, the README, the tagged versions and nothing else. A check run from inside the package (with `@testable import`, with your organisation's credentials, with private repositories visible) proves nothing about them.

The rules are in `rules.md`. Sections A to E restate, in our words, the practices Daniel Saidi ([@danielsaidi](https://github.com/danielsaidi), https://danielsaidi.com) taught in his talk "Best Practices in SDK Development" (Swift Leeds, 8 October 2025). Section F, and the checks below, are this skill's own additions; do not attribute them to him. Give every rule a verdict: meets, partly, fails, or not applicable, with a receipt.

## Checks to run, not read

A reviewer left alone reads files and greps. That finds the licence and the private links and misses the API. These nine checks are the part that does not happen without being asked for.

**Work in a scratch copy.** Every check that builds (1, 2, 6, 7, 8) runs in a copy of the package or in a consumer package beside it; building inside the repository under review writes into it.

Each of these has caught something that reading the source did not. Run them; mark every finding measured, read or inferred.

| # | Check | What it catches |
|---|---|---|
| 1 | **List the public surface.** In a scratch copy of the package run `swift package dump-symbol-graph --minimum-access-level public --skip-synthesized-members`; it prints where it wrote the files. For each of the package's own modules read `<Module>.symbols.json` and every `<Module>@*.symbols.json` (not `<Module>*`, which also matches another module whose name starts the same way). The main file, `<Module>.symbols.json`, holds the module's own declarations: its symbols whose path has one component are the root-level names; count them. The `<Module>@<Other>.symbols.json` files hold the public API the package adds to other modules' types (a SwiftUI view modifier, a notification name): list those members separately, leaving out the `swift.extension` nodes themselves. They are public API too, and are often the package's main entry point. | Over-exposure, accidental public members, a surface too big to learn (A1 to A6) |
| 2 | **Build an outside consumer package** in a scratch directory: depends on the package, plain `import`, walks the intended use as the README describes it, from creating the main type to reading a result. Build for the real platform (an iOS simulator destination for an iOS package). | Public types with no public initialiser or with internal members users need (A2, C2, C3) |
| 3 | **Negative control for check 2:** a consumer file that does what users must not be able to do (set internal state, call a helper). It must fail to compile. If it compiles, the state is exposed. | Mutable state and helpers that are public by accident (A3) |
| 4 | **Paste the README's install snippet into a scratch `Package.swift` and resolve it.** Exactly as written. | Version requirements no tag satisfies, invalid manifest syntax (D1) |
| 5 | **Count `@testable import` against plain imports in `Tests/`.** | No test sees the API as a user does (C2) |
| 6 | **Run the tests on the platform the package ships for,** not only the host. Read the CI workflow for which one CI runs. | Real code paths stubbed out on macOS and never tested (C1) |
| 7 | **Build the DocC documentation** (`xcodebuild docbuild -scheme <scheme> -destination <destination>`); read the warnings; read the landing page's `## Topics`. For rule D3, count doc comments across all of check 1's files for the module, main and `@`, leaving out `swift.extension` nodes: a documented symbol has a `docComment`, and the denominator is every remaining symbol in those files. That counts only what the package declares. Do not add `--skip-inherited-docs` to check 1's command. DocC's own coverage report (`OTHER_DOCC_FLAGS=--experimental-documentation-coverage`) is usable for its Types and Globals rows; its Members row includes members inherited from other frameworks, such as every SwiftUI view modifier on a view type, and must not be read as the package's coverage. | Broken symbol links, undocumented symbols, an uncurated type list (D2 to D5) |
| 8 | **API diff between existing tags.** The tool compares the current checkout with one baseline, so for each pair: check out the newer tag in a scratch copy that keeps its `.git` directory, then `swift package diagnose-api-breaking-changes <older-tag>`. | Whether past patch and minor releases changed public declarations incompatibly, and so what the stated policy would have to be. It sees declarations only: behaviour, serialization and assertion changes (rule E6) need the changelog and a read. It builds for the host, so a package that only builds for iOS needs another route (E1 to E3) |
| 9 | **Search for a stated versioning policy** and for `@available(*, deprecated` in the sources. | No policy; removals without deprecation (E1, E4, E5) |

## Going public: extra checks (rules F, not from the talk)

Do these before anyone changes the repository's visibility.

1. **Licence:** a `LICENSE` file exists and GitHub reports it.
2. **CI on self-hosted runners.** Read every workflow. A `pull_request` trigger with a self-hosted `runs-on` means a fork's pull request can run its code on your hardware once the repo is public. GitHub's approval requirement for outside contributors narrows this; it does not remove it. This is fixed before the flip, not after. Workflows that call a private repo's reusable workflows are flagged too.
3. **Private dependencies and neighbours:** every package URL in `Package.swift`, `Package.resolved` and any example project, and every repo the README sends the user to, checked for visibility. A README step that needs a private tool is a blocker or a scope decision for the owner.
4. **Internal material in the tree:** agent files (`AGENTS.md`, `CLAUDE.md`), plan and investigation notes, home-directory and volume paths, internal hostnames, people's names in comments, links to private issues, team identifiers.
5. **History scan:** `git log --all -p` searched for the same things plus tokens and keys. Report what is there. **Never rewrite history as part of a review**: that is the owner's decision, made before anything is run.
6. **Disclosures and leftovers:** the README says plainly if the package swizzles or uses private frameworks; stray test tags are listed for deletion by the owner; release workflows that publish binaries are named.
7. **Changing visibility, releases and tags are the owner's acts.** A clean review is a state, not a go.

## Report shape

Lead with one paragraph: releasable now, releasable after a named list, or not yet. Then the blocking items in priority order (security first, then anything that stops an outsider building, then API promises). Then the per-rule table with verdict, receipt and measured/read/inferred. Then what was not verified.

Separate "blocks making it public" from "fix before promising 1.0". They are different decisions.

## Common mistakes

| Mistake | Instead |
|---|---|
| Judging the API by reading the sources | Extract the symbol graph and compile a consumer |
| Tests pass, so the API works | Tests with `@testable import` see internals; add a plain-import target |
| Reviewing the README by reading it | Paste the snippet and resolve it |
| Tests pass on macOS | Run them on the platform the package ships for |
| Treating the history scan as optional because the tree is clean | The history is published with the repo |
| Fixing what the review found while reviewing | The reviewer reports; the owner decides and a builder fixes |
