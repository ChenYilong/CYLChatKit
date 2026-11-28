# CYLChatKit agent instructions

CYLChatKit is a legacy Objective-C chat UI framework and demo. The README marks the project as deprecated. Preserve existing behavior and public APIs unless a requested issue fix requires a change.

## Instruction format

Every rule has a tag. Each tag has a visible heading with its summary; the full text is in `docs/instructions/<tag>.md`, linked in the final table as `reference` (not required; do not read by default): open it only when a task touches the tag (a keyword of the tag appears in the task). Instruction files (this file, `instructions.md`, `docs/instructions.md`, `CLAUDE.md`) stay under 200 lines; what does not fit goes into the tag's file in `docs/instructions/`. Except for the final table, no other part of this file may contain links.

## Project layout and source of truth (tag: `project-layout`)

- `ChatKit/` holds the library (Xcode project and Podfile), `ChatKit-OC/` the demo, `CYLChatKit.podspec` the published target.
- Read the matching project skill before changing Xcode settings, public Objective-C symbols, localized strings, accessibility, commits, CI, or public comments.
- Full rule: at reference of this tag (not required; do not read by default).

## Objective-C and API rules (tag: `objc-api`)

- Core uses the `CYL` prefix (`cyl_` for category members); no `LCCK`, `lcck_`, `AVOS`, or `AVIM` names in core; released names stay unchanged.
- Guard every Liquid Glass (iOS 26+) API at compile time and at run time, inside `CYLChatLiquidGlass`; follow the public API comment format; issue-specific fixes cite the full HTTPS issue URL in a comment.
- Full rule: at reference of this tag (not required; do not read by default).

## Xcode and CocoaPods configuration (tag: `xcode-cocoapods`)

- Keep the Xcode 3.2 project format, the iOS 15.0 deployment targets, and explicit file references; validate the project before committing.
- Never commit `Podfile.lock` or other `*.lock` files; pin every dependency with an explicit version or a `:git` / `:commit` pin instead.
- Full rule: at reference of this tag (not required; do not read by default).

## CYLTabBarController dependency (tag: `cyltabbarcontroller`)

- Pin CYLTabBarController to its newest commit across all branches with `scripts/update-cyltabbarcontroller-commit.sh`.
- Examples integrate it with a plus button and its own plus child view controller, configured from a local configuration file.
- Full rule: at reference of this tag (not required; do not read by default).

## Swift examples and Swift compatibility (tag: `swift`)

- Examples are written in Swift only.
- Fix Objective-C / Swift interop in the core headers (including the `cyl_` naming rules) and keep the Objective-C to Swift name map in `docs/swift-guide.md` current.
- Full rule: at reference of this tag (not required; do not read by default).

## Internationalization and localization (tag: `localization`)

- Each layer has its own localization macro or accessor; `.strings` tables in the bundles are complete; no hard-coded display text.
- Core and example bundles stay strictly separate.
- Full rule: at reference of this tag (not required; do not read by default).

## Accessibility (tag: `accessibility`)

- Full VoiceOver and low-vision support in the core and the examples: meaningful localized labels, stable identifiers, Dynamic Type, sufficient contrast, and Reduce Motion.
- Verify accessibility first.
- Full rule: at reference of this tag (not required; do not read by default).

## CI/CD and test environments (tag: `ci-cd`)

- GitHub CI runs on macOS 26; local runs use macOS 27 with Xcode 27; keep the workflows aligned with the reference workflow.
- Every CI run that builds code produces and reports demo screenshots.
- Full rule: at reference of this tag (not required; do not read by default).

## Git changes (tag: `git`)

- Keep each change scoped; keep `.gitignore` aligned with CYLTabBarController's.
- Record unfinished work as a `TODO` in `docs/`; every commit message body contains the author line.
- Full rule: at reference of this tag (not required; do not read by default).

## Commitizen defaults (tag: `commitizen`)

- Before every `git cz` commit, create the `NO_AUTO_SYNC` file in the repository root.
- On a branch other than `master` / `main`, commit and push as soon as the work is written; on `master` / `main`, ask first.
- Use the Commitizen format and types; the `commit-msg` hook removes `Co-Authored-By:` lines.
- Full rule: at reference of this tag (not required; do not read by default).

## Finding the document a prompt refers to (tag: `docs-lookup`)

- When a prompt mentions a related document without naming it, find it in memory and the conversation context first: prefer the file mentioned most often and most recently.
- If it is still unclear which document is meant, create a new document instead of searching for one.
- Never scan the contents of every file under `docs/`, and never read a document under `docs/` in full unless the owner explicitly names that document and asks for a full read, or authorizes it.
- Full rule: at reference of this tag (not required; do not read by default).

## Reply greeting (tag: `reply-greeting`)

- Start every reply with `Hi, <OS>/<project>:`, then answer. `<OS>` is the session's operating system; `<project>` is the folder name of the Git project being worked on (the repository root), not the folder where the agent was launched.
- Example: an agent launched in a parent folder `workspace/` that then runs `cd workspace/CYLTabBarController` starts with `Hi, macOS/CYLTabBarController:`, not `Hi, macOS/workspace:`.
- Full rule: at reference of this tag (not required; do not read by default).

## Tag reference

| Tag | Heading | Reference (not required; do not read by default) |
|:---|:---|:---|
| `project-layout` | Project layout and source of truth | [reference](docs/instructions/project-layout.md) (not required; do not read by default) |
| `objc-api` | Objective-C and API rules | [reference](docs/instructions/objc-api.md) (not required; do not read by default) |
| `xcode-cocoapods` | Xcode and CocoaPods configuration | [reference](docs/instructions/xcode-cocoapods.md) (not required; do not read by default) |
| `cyltabbarcontroller` | CYLTabBarController dependency | [reference](docs/instructions/cyltabbarcontroller.md) (not required; do not read by default) |
| `swift` | Swift examples and Swift compatibility | [reference](docs/instructions/swift.md) (not required; do not read by default) |
| `localization` | Internationalization and localization | [reference](docs/instructions/localization.md) (not required; do not read by default) |
| `accessibility` | Accessibility | [reference](docs/instructions/accessibility.md) (not required; do not read by default) |
| `ci-cd` | CI/CD and test environments | [reference](docs/instructions/ci-cd.md) (not required; do not read by default) |
| `git` | Git changes | [reference](docs/instructions/git.md) (not required; do not read by default) |
| `commitizen` | Commitizen defaults | [reference](docs/instructions/commitizen.md) (not required; do not read by default) |
| `docs-lookup` | Finding the document a prompt refers to | [reference](docs/instructions/docs-lookup.md) (not required; do not read by default) |
| `reply-greeting` | Reply greeting | [reference](docs/instructions/reply-greeting.md) (not required; do not read by default) |
