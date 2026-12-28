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

## 3 · An id error on an item that was just saved
- **Generated:** `NewItemActivity` worked out the form's errors from the live list on every redraw:
  `if (showErrors) validate(fields, items)`.
- **Why wrong:** after one rejected Save, `showErrors` stays true. The next, successful Save adds the item to
  that list, so the form (still visible while the screen closes) finds its own id there and can show "Another
  item already uses this id" although the item was saved.
- **Found by:** an AI code review of the finished app, following Save line by line. Not seen on a device.
- **Fix:** commit `ad9ad68` sets `showErrors = false` before `repository.add(fields)`.
- **Rule:** when a check reads live data, ask what it says right after our own change to that data.

## 4 · TalkBack text says "Returned" on every row
- **Generated:** the small "Returned" caption under each checkbox was an ordinary `Text` inside a clickable card.
- **Why wrong:** a clickable card joins the texts inside it into one spoken description, so an item that is not
  returned is also read out as "Returned".
- **Found by:** the same AI code review, reading `ItemRow` for accessibility. Not yet tried with TalkBack.
- **Fix:** commit `ad9ad68` hides the caption from TalkBack (`clearAndSetSemantics {}`); the checkbox has its own
  description and state. `LostFoundFlowTest` now checks the row's text.
- **Rule:** inside a clickable card, check what all the texts say when they are read as one sentence.

## 5 · The Hebrew text never showed
- **Generated:** the Hebrew strings in `res/values-he/`.
- **Why wrong:** Android looks Hebrew up under its old code, `iw`. The layout turned right to left, but every text stayed in English.
- **Found by:** a later AI review that ran the app: proven on the emulator with the A1 app, which had the same folder.
- **Fix:** the folder is now `res/values-iw/`; `HebrewStringsTest` asks for a Hebrew string the way a Hebrew phone does.
- **Rule:** check a translation on a device or emulator, not only by reading the strings file.

## 6 · The UI tests could not run on a new emulator
- **Generated:** Espresso 3.6.1 in `gradle/libs.versions.toml`.
- **Why wrong:** it calls an Android method that is gone in API 37, so all 8 `LostFoundFlowTest` tests failed before
  the app was even checked. They had passed on API 34.
- **Found by:** an AI review that ran the tests in Android Studio on an API 37 emulator (`NoSuchMethodException:
  InputManager.getInstance`).
- **Fix:** Espresso 3.7.0, with the matching test runner 1.7.0 and ext-junit 1.3.0.
- **Rule:** run the UI tests on the emulator you will demo on, not only on an older one.

## 7 · An empty strip above the keyboard
- **Generated:** `.padding(padding).imePadding()` on the form's `Column` in `ItemFormContent`.
- **Why wrong:** the Scaffold's padding already holds the navigation bar's height, and the keyboard's height includes it
  too. It was counted twice, which left an empty strip above the keyboard that cut off the Save button.
- **Found by:** an AI review, in the code and then on the emulator with the keyboard open.
- **Fix:** `.consumeWindowInsets(padding)` between the two.
- **Rule:** look at every form with the keyboard open.

## For the students
The brief asks for **at least 3** things the agent got wrong. Entries 1 and 2 were found while building, 3 to 7
in a later AI review. Add your own findings below from reviewing the code and running the app on the emulator or a phone
(for example: the Intent flow between the four Activities, the returned checkbox staying in sync between
list and details, back behaviour, rotation on the forms, Hebrew, dark mode, TalkBack).

<!-- Add your findings here, in the same format. -->
