# Rules

## Credit

Sections A to E are a restatement, in our own words, of practices taught by **Daniel Saidi** in his talk **"Best Practices in SDK Development: Building a Great Developer Experience"**, Swift Leeds, 8 October 2025.

- Talk page and slides: https://danielsaidi.com/talks/2025/10/08/best-practices-in-sdk-development
- Video: https://www.youtube.com/watch?v=D7NuxbnY1K0
- GitHub: [@danielsaidi](https://github.com/danielsaidi) · Website: https://danielsaidi.com

The ideas in A to E are his; watch the talk for his own explanation and examples. In a few places a rule goes one step past his words to make it checkable (B3 stated as a general rule, the requirement of a plain-import test target in C2, "every" in D3, the forwarding member in E5); those steps are ours. The wording of each rule as a checkable statement, and any error in restating him, is ours. Section F is not from the talk.

The talk's three goals: the package's API should be as pleasant to use as an app's interface; developers must be able to trust it not to break between versions; when it has to break, the author walks users through the change.

## A. API design: the public API is the package's user interface

- **A1. Public is deliberate.** Everything in a Swift package is internal by default. Each type the user is meant to use is marked `public`, and `open` only where subclassing is intended.
- **A2. Members are deliberate too.** A public type's members are internal by default. Each member is given the access level its use requires; a public type whose needed members are internal is unusable.
- **A3. Do not over-expose.** Not everything is public. Each public symbol is a maintenance promise; expose only what users should use.
- **A4. Keep the top level small.** The set of root-level types is the API surface. A feature that shows 40 to 50 root-level types on autocomplete is "the death of your public API".
- **A5. Use namespaces to manage it.** Options he names: nest types in a struct or enum; several library products in one package (he finds this more confusing); extract unrelated parts into their own package.
- **A6. Promote the important types, nest the rest.** His own choice, which he calls subjective: the few types users reach for first stay top-level; everything else nests in a namespace extension. The rule is that the layout guides users to the most important part.

## B. System design: so the author is not breaking the API later

- **B1. Changing a public protocol is a breaking change.** A design that keeps needing protocol changes is a warning sign.
- **B2. Prefer types to primitive values where it matters.** A `String` or `Bool` parameter or return in a central API cannot grow. Pass a request type, return a result type, hold options in a settings type: each can gain fields without breaking callers.
- **B3. Keep implementation details out of protocols.** A settings value that only one implementation needs does not belong in the protocol.
- **B4. Consider async for request/response shaped APIs,** so the design can scale later.
- **B5. Enums for a closed set of options** the package handles exhaustively; the package can then attach behaviour to each case.
- **B6. Structs for open-ended, customisable values** (styles, configuration): the package ships a standard value, users override fields, and the package does not validate what it need not care about.

## C. Testing

- **C1. Unit tests, and integration and regression tests where they apply.**
- **C2. Test the public API without `@testable import`.** He calls these "API design tests". With `@testable`, tests pass against internal initialisers and members that users cannot reach, so a type can be public and still impossible to construct. He shipped broken code this way "many times". At least one test target imports the package the way a user does and exercises the intended public use.
- **C3. Public types meant to be constructed have a public initialiser.** The specific failure C2 catches.

## D. Documentation

- **D1. A good README:** what it is, installation, getting started, features.
- **D2. DocC, with a main article** that covers the same ground as the README.
- **D3. Every public symbol has a doc comment.** Everything public appears in DocC.
- **D4. Long explanations go in articles,** not in ever-growing source comments.
- **D5. Curate Topics by hand.** Without a manual `## Topics` section DocC dumps every public type into one flat list. One article per feature, each linking the types for that feature; the main page lists only what was chosen for it.
- **D6. Host the generated documentation** (he names GitHub Pages).

## E. Versioning

- **E1. Choose a versioning strategy before the public release, and state it.**
- **E2. His strategy:** while at 0.x, minor versions may break; from 1.0, semantic versioning.
- **E3. Semantic versioning is a contract.** Breaking changes only in a major version; minor for new features without breakage; patch for fixes and small changes.
- **E4. Deprecate before removing.** Mark the old symbol deprecated well ahead, tell users what to do, keep the deprecated code working (he moves it to its own folder), and remove it only at a major version.
- **E5. Renames keep the old name alive.** A `typealias` (or forwarding member) under the old name, annotated `@available(*, deprecated, renamed:)`, so users get a one-click fix; where it is not a plain rename, `message:` with guidance. Fixing only your own tests after a rename is not a fix.
- **E6. Breaking is wider than removing.** His slides list more kinds of breaking change than removals and changes to method signatures, protocol design or class inheritance. Among them: raising the deployment target, adding an enum case, adding `async` or `throws`, adding a parameter with no default, removing a default value, changing optionality, changing a serialization format, tightening assertions. Review a release's diff against this list before choosing the version number.

For the mechanical side of a release (validating git and the package, building, testing, DocC, version bumps) see his MIT-licensed [SwiftPackageScripts](https://github.com/danielsaidi/SwiftPackageScripts). This skill does not restate it.

## F. Going public (not from the talk)

The talk is about packages that are already distributed. These are preconditions for making a private repository public. They are this skill's additions, not Daniel Saidi's.

- **F1. A licence file.**
- **F2. Nothing private leaks:** no secrets, internal hostnames, private-repo dependencies, or internal planning notes in the tree or in the history that would be published.
- **F3. A user outside your organisation can build and use it** from the README alone: no dependency on private tools or packages.

