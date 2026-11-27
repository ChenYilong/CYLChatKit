# Objective-C and API rules

## Naming and prefixes

- Core (`ChatKit/`) uses the `CYL` prefix for classes, protocols, typedefs, enums, constants, and C functions, following the CYLTabBarController naming rules. Category methods and properties use `cyl_` (setter `setCyl_name:`). Core contains no `LCCK`, `lcck_`, `AVOS`, or `AVIM` (in any letter case); keep it that way. Comments describe LeanCloud types in words instead of naming them. Keep vendor code and third-party APIs unchanged.
- Each header/implementation filename must match its primary type. Name new category files `Type+CYLExtension.h` / `.m`.
- Before adding a `CYL` name to core, check that `CYLTabBarController` (the commit pinned in `ChatKit-OC/Podfile`, see [cyltabbarcontroller.md](cyltabbarcontroller.md)) and `CYLDeallocBlockExecutor` (a core dependency) do not already define the same class, header, macro, constant, or category selector. The pinned commit moves, so repeat the check when you work on a name that could clash. Use a `CYLChat` prefix for core names that would collide (for example `CYLChatBaseViewController`, `CYLChatConstants.h`).
- **Naming rule, copied from CYLTabBarController's AGENTS.md.** Every class, protocol, type, function, and constant starts with `CYL`. Category methods and properties start with `cyl_` (also for extensions of system types in other languages). Name each file after its main type. When code is copied in from another project, remove its foreign prefix (`AG`, `JZ`, `XX`, `My`, `QMUI`, `JX`, `LCCK`, and so on), rename its symbols, files, and references, and keep a credit comment with the original name and source. The rule applies to sample apps too (CYLTabBarController's is `CYLDemoTheme`). Already shipped public names stay (the rule is for new code); see `.agents/skills/cylchatkit-objc-naming/SKILL.md` and `docs/naming.md`.
- The facade class is `CYLChatKit` (it was `LCChatKit`; renamed in the naming review recorded in `docs/naming.md`). `ChatKitHeaders.h` keeps its name. The core resource names `Other.bundle` and the table `LCChatKitString` also keep their names (never rename a core bundle, table, or key).
- The demo (`ChatKit-OC/`) follows the same rule with the `CYLDemo` prefix (`CYLDemoUser`, `CYLDemoChatKitExample`), `CYLDEMO_` for macros, and `cyl_demo_` for its category methods, so a demo name never clashes with a core `CYL` name or with a `cyl_` selector of core or CYLTabBarController. It uses the core `CYL` API. The demo contains no `LCCK` or `lcck_`.
- Vendored libraries keep their upstream identifiers only when they are pre-built binaries or C libraries that cannot be renamed (the `lame` framework) and third-party APIs used by name (LeanCloud `AVIM*` types, CYLTabBarController); every vendored Objective-C source file in core or the demo follows the copied-code rule.
- Do not rename released symbols just to normalize naming beyond the changes listed in `docs/naming.md`.
- Preserve existing public names, including historical spellings, to avoid breaking clients. New identifiers should follow the naming skill.
- Use full HTTPS GitHub issue URLs in code comments that explain issue-specific fixes.

## Liquid Glass (iOS 26+) guard

- **Guard every Liquid Glass (iOS 26 and later) API.** Code that uses SDK APIs newer than the iOS 15 deployment target, above all the Liquid Glass material (`UIGlassEffect` and other iOS 26 symbols), sits behind both guards: at compile time `#if defined(__IPHONE_26_0) && __IPHONE_OS_VERSION_MAX_ALLOWED >= __IPHONE_26_0` (the library must still build with an older Xcode), and at run time `if (@available(iOS 26.0, *))`. Core keeps this code in `CYLChatLiquidGlass`, whose `+isActive` also honors the app's `UIDesignRequiresCompatibility` opt-out, as CYLTabBarController's `+[CYLConstants isLiquidGlassActive]` does. Other core files call that class and keep their existing styling when it answers `NO` or `nil`, so they contain no guards and no iOS 26 symbols. A Liquid Glass style adaptation only changes the look, never behavior, layout constants, or public API on an older SDK or system.

## Code comments

Read `.agents/skills/cylchatkit-comments/SKILL.md` before writing or changing a public declaration.

- A public API comment is a documentation comment that callers see in Quick Help, DocC, and the generated interface, so it is written for Objective-C and Swift callers at once. In iOS code (Objective-C headers) use this block, never stacked `//` or `///` lines:

  ```objc
  /*!
   * One-sentence summary.
   *
   * @param name What the parameter means, including nil behavior.
   * @return What is returned, including when it is nil.
   */
  ```

  One block per declaration, placed directly above it. Do not use `/** */` (one style only), and do not stack `//` or `///` lines to build a multi-line comment.
- **Single-line public API comments use the same block format.** A one-sentence comment is still written as `/*!` / ` * text` / ` */` on its own lines above the declaration: no `/*! text */` on one line, no trailing `/**< */`, `/*!< */`, `///<`, or `//` after a declaration (enum cases and properties included). One comment format per public API file, for multi-line and single-line comments alike. This applies to every platform and language: pick the platform's official doc-comment form below and use it for every public API comment in that file, short or long.
- Swift: every public API comment, one line or several, is one `/** ... */` block with Markup (`- Parameter`, `- Returns`, `- Note`), never `///` lines, so a file has one format.
- **The official rules decide the format.** Every comment format follows the official documentation rules of its platform and language; where this section and the official rule differ, the official rule wins and this section is corrected. The two project rules stay on top of it: one comment format per public API file, and single-line comments in the same form as multi-line ones.
  - Block form is official, so single-line comments are blocks too: Objective-C (Apple and clang doc comments, `/*! ... */`, chosen above), Swift (DocC reads `/** ... */`; this project uses it so Swift matches the Objective-C headers), Kotlin (KDoc `/** ... */`), Java (Javadoc `/** ... */`), TypeScript (TSDoc `/** ... */`), JavaScript (JSDoc `/** ... */`), Python (PEP 257 docstrings, triple quotes on their own lines even for one sentence).
  - Line form is official: Dart and Flutter (Effective Dart: `///`), Go (Go Doc Comments: `//` directly above the declaration, starting with its name), Rust (`///`; the style guide prefers line doc comments), C# (`///` with XML tags such as `<summary>`). There every public API comment in the file, single-line or multi-line, uses that line form; never mix it with block comments in the same file.
  - A language whose tool has only one doc-comment form uses it for every comment in the file.
- Comments are English. Describe LeanCloud types in words in core. Do not document commented-out code, and delete it instead of keeping it.
- `scripts/check-comments.py` (CI job `Naming and comment rules`) fails on `///`, stacked `//`, `/** */`, one-line `/*! text */`, and trailing `/**<` / `///<` / `//` comments in core headers. Record undocumented public declarations as `TODO` in `docs/api-comments.md`.
- Write repository instructions, skills, comments, and user-facing documentation in English.
