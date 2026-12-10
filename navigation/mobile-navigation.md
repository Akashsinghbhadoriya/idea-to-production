# Mobile Navigation Patterns

Use this guide when designing or auditing app navigation. Start with what users need to reach, what they expect the Back action to do, and what should stay put when they switch sections. Pick patterns that solve a real problem rather than adding all 15.

## 10 Patterns to Consider

| # | Pattern | When to use it and what to watch for |
| --- | --- | --- |
| 1 | Shrinking tab bar | Give scroll-heavy screens more room by minimizing the bar as users scroll down and restoring it as they scroll up. Keep primary destinations easy to reach. |
| 2 | Floating pill | Separate the tab bar visually from the content. Keep labels legible over busy backgrounds and reserve enough space to reach content underneath. |
| 3 | Expanding action menu | Let a primary action, such as Create, expand into a short menu of related actions. Keep it visually and semantically distinct from tabs that switch destinations. |
| 4 | Swipe between tabs | Add a swipe as a shortcut for peer sections, with an indicator that follows the gesture. Keep tap targets available and avoid conflicts with Back, carousels, sliders, and maps. |
| 5 | Animated tab icons | Use a brief animation to confirm selection. Keep a clear selected state when motion is reduced or disabled. |
| 6 | Bottom search | Put frequently used search within thumb reach. Check that the search input and results still work comfortably when the keyboard is open. |
| 7 | Push-over drawer | Move the main screen aside as a drawer opens to keep the previous screen in context. Use it only if a drawer already makes sense for the app's structure. |
| 8 | Long-press shortcuts | Put optional shortcuts such as account switching behind a long press. Provide a visible, accessible path to the same action. |
| 9 | Collapsing title | Start with a prominent page title and condense it into the navigation bar while scrolling. Keep the current screen identifiable in both states. |
| 10 | Swipe back from more of the screen | Consider a wider swipe area only if the platform and screen support it without interfering with controls. Preserve standard Back behavior and a visible alternative. |

## 5 Ways to Refine Navigation

| # | Pattern | When to use it and what to watch for |
| --- | --- | --- |
| 11 | Reselect the active tab | Give people a quick way to scroll to the top or return to the tab's root. If repeated taps do both, define the order and test for accidental resets. |
| 12 | Preserve state per tab | Restore the navigation stack, scroll position, and filters when users switch away and return. |
| 13 | Hide tabs in focused flows | Keep checkout, capture, editing, or onboarding self-contained when appropriate. Use a distinct flow with a clear way to finish or exit rather than hiding tabs across ordinary screens. |
| 14 | Meaningful badges | Use a dot for new activity and a count only when the number helps people act. Make the badge accessible and clear it when the relevant activity has been seen or addressed. |
| 15 | Light haptic feedback | If useful, add subtle feedback on a successful tab change. Respect system settings and never rely on haptics alone to signal selection. |

## Copy-Ready Navigation Audit Prompt

Paste this into your coding assistant with the app project open. The first pass is an audit and plan, not an implementation.

```text
Act as a senior product designer and mobile engineer. Improve navigation where it helps users find their way, return to previous screens, or resume what they were doing. Prefer native, familiar behavior over decorative changes.

1. Map the current navigation. Identify the framework and routing setup. List top-level destinations, stacks, drawers, modals, and sheets. Draw a text map that shows how users move between screens, and identify concrete usability issues in the main flows.

2. Audit all 15 patterns: shrinking tab bar, floating pill, expanding action menu, swipe between tabs, animated tab icons, bottom search, push-over drawer, long-press shortcuts, collapsing title, wider swipe-back area, active-tab reselection, per-tab state preservation, focused flows without tabs, meaningful badges, and light tab-change haptics. For each, report status (HAVE / PARTLY / MISSING), recommendation (KEEP / ADD / SKIP), why, and where it applies.

3. Propose a short plan ranked by user impact and implementation effort. Recommend only the patterns that address a clear need. Name the screens or components affected, and flag any new dependency with a reason. Prefer native APIs and existing dependencies. Do not edit files or implement anything until I approve the plan.

4. After approval, implement the agreed changes using reusable components where useful. Preserve native Back behavior, including Android predictive back where supported. Avoid gesture conflicts and keep a visible alternative to gestures. Keep the primary tab set small, aim for five or fewer on phones, and use clear text labels. Respect system motion and haptics settings. Use native timing by default; keep custom transitions brief.

5. Report what changed and what still needs manual verification. Include checks for one-handed use, small and large phones, larger text, reduced motion, VoiceOver or TalkBack, gesture conflicts, and restoring tab state.
```

## Testing Checklist

- [ ] Reach and identify primary destinations one-handed on small and large phones.
- [ ] With larger system text, check that labels stay readable and controls don't overlap.
- [ ] With VoiceOver or TalkBack, confirm each tab's label, selected state, badge meaning, and focus order.
- [ ] With reduced motion enabled, confirm transitions are reduced without losing feedback or orientation.
- [ ] Verify system Back and in-app Back, including Android predictive back where supported. Check any custom swipes against carousels, sliders, and maps.
- [ ] Switch tabs and return to check saved scroll position, filters, and navigation history. Verify that focused flows have a clear exit.

## Platform References

- [Apple Human Interface Guidelines: Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars)
- [Apple SwiftUI: Tab bar minimization](https://developer.apple.com/documentation/swiftui/tabbarminimizebehavior)
- [Android Developers: Layouts and navigation patterns](https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns)
- [Android Developers: Predictive back design](https://developer.android.com/design/ui/mobile/guides/patterns/predictive-back)
