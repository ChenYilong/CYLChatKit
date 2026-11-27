# Project layout and source of truth

- `ChatKit/` contains the library, its Xcode project, and library Podfile.
- `ChatKit-OC/` contains the demo, its Xcode project, and demo Podfile.
- `CYLChatKit.podspec` defines the published library target.
- For behavior, code is authoritative; keep related project configuration and documentation consistent with it.
- Read the applicable project skill before changing Xcode settings, introducing public Objective-C symbols, or touching localized strings:
  - `.agents/skills/cylchatkit-xcode-compat/SKILL.md`
  - `.agents/skills/cylchatkit-objc-naming/SKILL.md`
  - `.agents/skills/cylchatkit-localization/SKILL.md` (before adding or changing localized strings, tables, or bundles)
  - `.agents/skills/cylchatkit-accessibility/SKILL.md` (before adding or changing any control, text, cell, or screen)
  - `.agents/skills/cylchatkit-commit/SKILL.md` (before every commit)
  - `.agents/skills/cylchatkit-cicd/SKILL.md` (before running a build or test, or changing the workflow)
  - `.agents/skills/cylchatkit-comments/SKILL.md` (before writing or changing a public declaration or its comment)
