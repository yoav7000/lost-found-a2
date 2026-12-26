# Lost & Found App, list (A2)

Assignment 2 of Mobile Application Development (681180), Colman College. A3 and A4 build on this app.

A simple lost and found board in Jetpack Compose and Material 3. People report items they lost or found,
see every item in a list with its picture, title, id and a **Returned** checkbox, open an item's details,
and edit or delete it. The data lives in memory while the app runs, as in class.

See [SPEC.md](SPEC.md) for the behaviour and acceptance checks, [CLAUDE.md](CLAUDE.md) for the agent's rules
and [REVIEW_LOG.md](REVIEW_LOG.md) for what was caught in review.

## Screen recording
▶ **Screen recording:** [1–3 minute demo](ADD-LINK-HERE) <!-- Students: replace ADD-LINK-HERE with the link to your recording (not the video file). -->

## Requirements
- Android Studio (current stable) with JDK 17 (the one bundled with Android Studio is fine).
- An emulator or phone on **Android 8.0 (API 26) or newer**.

## Run it
1. Clone the repo and open the folder in Android Studio (**File › Open**).
2. Let Gradle sync, pick an emulator or a phone, and press **Run ▶**.

From a terminal:
```
./gradlew assembleDebug        # builds app/build/outputs/apk/debug/app-debug.apk
./gradlew testDebugUnitTest    # repository and validation tests, plus the Paparazzi renders
./gradlew :app:recordPaparazziDebug   # optional: screenshots in app/src/test/snapshots/images
```
On Windows use `gradlew.bat` instead of `./gradlew`.

The app starts with three sample items. Everything you add is gone when the app process ends.

## What it does, mapped to the brief
| Brief | In the app |
|---|---|
| Items list: picture, title, id, returned checkbox; checkbox changes the status; row opens details | `ui/list/`: `MainActivity` and `ItemListContent`, a `LazyColumn` of cards keyed by the item's key |
| New item, one static picture for every item | `ui/newitem/NewItemActivity`, picture `res/drawable/item_picture.xml` |
| Item details | `ui/details/ItemDetailsActivity` and `ItemDetailsContent`; closes itself if the item is deleted |
| Edit item: update or delete, every field editable, the id too | `ui/edit/EditItemActivity` with the shared form `ui/form/ItemFormContent` |
| Fields: title, id, contact phone, location, returned | `data/LostItem.kt` |
| Each screen a separate Activity opened with an `Intent` | Each Activity has `newIntent(context, key)`; the Intent carries only the item's key (`EXTRA_ITEM_KEY`) |
| In-memory model, no database | `data/ItemRepository.kt`, one shared instance (`ItemRepository.shared`) with a `StateFlow` list |
| "Make sure the data is updated correctly" | Items are identified by an internal key that never changes, so editing the visible id keeps the same item. Title and id are required and an id cannot be used twice (`data/ItemValidation.kt`) |

Also: Material 3 theme in light and dark (`ui/theme/`), strings in English and Hebrew (`res/values`,
`res/values-he`), form text survives rotation.

## Tests and CI
- `app/src/test/.../data/`: unit tests for the repository (add, update, delete, toggle, keys) and validation.
- `app/src/test/.../screenshots/ScreenshotTest.kt`: Paparazzi renders of each screen, light and dark.
- GitHub Actions (`.github/workflows/android.yml`) runs `assembleDebug` and `testDebugUnitTest` on every push
  and pull request, and publishes the screenshots to the `screenshots` branch on pushes to `main`.

## Submission
Public repo, tag `a2` on the submitted commit, link on the course Moodle. See [AI_DECLARATION.md](AI_DECLARATION.md).
