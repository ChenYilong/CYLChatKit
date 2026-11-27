# Accessibility

Copied and adapted from CYLTabBarController's AGENTS.md ("Accessibility is required everywhere"). Accessibility is required everywhere in this project: the library (`ChatKit/`, shipped through CocoaPods) and every example fully support blind and low-vision users (VoiceOver, Voice Control, Switch Control, Dynamic Type, and the system display settings). This applies to new code, to code you change, and to existing code you review: fix what is missing when you meet it. Read `.agents/skills/cylchatkit-accessibility/SKILL.md` before touching a control, a text, a cell, or a screen.

## Blind users (VoiceOver, Voice Control, Switch Control)

- Every control and every piece of text is an accessibility element with a meaningful label, and a value, a trait (button, selected, static text), a state, and a hint where they help. Image-only buttons always get a label.
- A list row, a message row, or a contact row is one element (name, content, unread count, status in one label), not a dozen stops on avatar, name, bubble, and icons; its taps (avatar, resend, play) are `accessibilityActivate` and `accessibilityCustomActions`.
- Hide purely decorative views from accessibility (`isAccessibilityElement = NO`, `accessibilityElementsHidden`); never leave an interactive view without a label.
- Every interactive element has a stable, non-localized `accessibilityIdentifier` (`CYLChatBarSendButton`) for UI tests.
- Labels, hints, values, and action names are localized: they go through the layer's localization macro like any other text (see [localization.md](localization.md)), so VoiceOver speaks the app's language.
- When a panel or screen changes under the user, post `UIAccessibilityLayoutChangedNotification` or `UIAccessibilityScreenChangedNotification`.

## Low-vision users (visual accessibility)

- All text scales with Dynamic Type: system text styles or `UIFontMetrics` with `adjustsFontForContentSizeCategory`, with a `maximumPointSize` only where the layout cannot grow, and layouts that survive the accessibility sizes.
- State is never conveyed by color alone; text and controls keep enough contrast; touch targets are at least 44 x 44 pt where the design allows.
- Respect Reduce Transparency, Increase Contrast, Bold Text, and Reduce Motion. The Liquid Glass material (see [objc-api.md](objc-api.md)) adapts to them by itself; never force a material or an animation on top of that.

## Verification

- **Verify through accessibility first.** Automated checks drive the UI through accessibility: find elements by their accessibility label or identifier, and fall back to coordinates only when no element can be found, then file the missing label as a bug and fix it. In CI the demo writes the accessibility tree of each screen (`-CYLDemoAccessibilityDump YES`), `scripts/demo-screenshots.sh` prints it and fails when an expected element is missing (`expect_accessibility`), and it takes a screenshot at a large Dynamic Type size. Add an expectation for every control a CI screen shows.
- **Other platforms** use their own APIs with the same rules: Android `contentDescription`, `importantForAccessibility`, `stateDescription` (TalkBack); React Native `accessible`, `accessibilityRole`, `accessibilityLabel`; Flutter `Semantics`, `ExcludeSemantics`.
- Record gaps as `TODO` in `docs/accessibility.md`. The convention: every component and every text of this project supports accessibility. A change that adds a control or a text without it is not done.
