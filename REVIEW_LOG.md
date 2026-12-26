# REVIEW_LOG

What the agent (Claude Code) got wrong while building A2, how it was noticed and fixed, and the rule that
prevents it next time. Format from the course: Generated / Why wrong / Found by / Fix / Rule.

Only real mistakes are listed. The agent had no emulator, so it checked its work through GitHub Actions
(build and unit tests) and the Paparazzi screenshots that CI publishes on the `screenshots` branch.

## 1 · Cards and dividers in Material's default purple
- **Generated:** light and dark colour schemes (`ui/theme/Theme.kt`) that set primary, secondary, surface,
  surfaceVariant and outline, but not the `surfaceContainer*` roles or `outlineVariant`.
- **Why wrong:** Material 3 cards use `surfaceContainerHighest` and dividers use `outlineVariant`. Left unset,
  they fall back to the Material baseline, so every list card was lavender and the dividers on the details
  screen were purple-grey, off the app's teal theme, in both light and dark.
- **Found by:** looking at `01_list_light.png`, `01_list_dark.png` and `05_details_light.png` from the first
  CI screenshots run (commit `f7435aa`).
- **Fix:** commit `de1019d` adds `outlineVariant`, `surfaceDim`, `surfaceBright` and all five
  `surfaceContainer*` colours, tinted to the teal neutrals, to both schemes.
- **Rule:** a custom colour scheme sets every role the app's components use; check the screenshots in light
  and dark after any theme change.

## 2 · A neon top bar and add button in light mode
- **Generated:** `primaryContainer` in the light scheme = the teal palette's 90 tone, `0xFF74F8E5`, which the
  top app bars and the floating add button use.
- **Why wrong:** at full width on the top bar that tone reads as a glaring neon mint, much louder than the rest
  of the screen, and it makes the title harder to read.
- **Found by:** the same first CI screenshots (`01_list_light.png`, `03_new_item_light.png`).
- **Fix:** commit `de1019d` uses a muted teal, `0xFFBFEAE2`; dark mode was fine and is unchanged.
- **Rule:** pick container colours by looking at them on a real screen (preview or screenshot), not only from
  the tonal palette's numbers.

## For the students
The brief asks for **at least 3** things the agent got wrong. The two above are all the agent found in its own
build. Add your own findings below from reviewing the code and running the app on the emulator or a phone
(for example: the Intent flow between the four Activities, the returned checkbox staying in sync between
list and details, back behaviour, rotation on the forms, Hebrew, dark mode, TalkBack).

<!-- Add your findings here, in the same format. -->
