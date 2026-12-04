# swift-package-release-review

An agent skill: rules and runnable checks for reviewing a Swift package before it is released publicly, or before it promises a 1.0.

## Credit

This skill is directly inspired by **Daniel Saidi**'s talk **"Best Practices in SDK Development: Building a Great Developer Experience"** (Swift Leeds, 8 October 2025).

- Talk page and slides: https://danielsaidi.com/talks/2025/10/08/best-practices-in-sdk-development
- Video: https://www.youtube.com/watch?v=D7NuxbnY1K0
- Daniel Saidi on GitHub: [@danielsaidi](https://github.com/danielsaidi)
- His website: https://danielsaidi.com

The practices in `rules.md` sections A to E (API design, system design, testing, documentation, versioning) are his. We restated them in our own words as statements a reviewer can check; we did not copy his slides or code samples. If a rule misstates him, the error is ours: watch the talk. This is not his project and he has not reviewed or endorsed it.

What we added: the checks to run in `SKILL.md`, and section F of `rules.md` (preconditions for making a private repository public).

Related work of his worth using alongside this: [SwiftPackageScripts](https://github.com/danielsaidi/SwiftPackageScripts) (MIT) for the mechanics of a release, and his posts [Swift Enums vs Structs](https://danielsaidi.com/blog/2025/05/26/swift-enums-vs-structs) and [SwiftLeeds Questions and Answers](https://danielsaidi.com/blog/2025/10/11/swiftleeds-questions-and-answers).

## Contents

- `SKILL.md`: when to use it, the checks to run, the report shape.
- `rules.md`: the rules, A to F.

## Status

Early: used once, on one package, and not yet re-run end to end in this form.

## Licence

MIT; see `LICENSE`. The licence covers this repository's text. Daniel Saidi's talk, slides and posts remain his.
