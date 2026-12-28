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
- Android Studio (current stable). Gradle 8.11.1 needs JDK 17 to 23. Newer Android Studio versions bundle JDK 25, and
  the first sync then fails with "Incompatible Gradle JVM version". Choose a JDK 17 or 21 in **Settings › Build,
  Execution, Deployment › Build Tools › Gradle › Gradle JDK** and sync again.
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
`res/values-iw`), form text survives rotation.

## Tests and CI
- `app/src/test/.../data/`: unit tests for the repository (add, update, delete, toggle, keys) and validation.
- `app/src/test/.../screenshots/ScreenshotTest.kt`: Paparazzi renders of each screen, light and dark.
- GitHub Actions (`.github/workflows/android.yml`) runs `assembleDebug` and `testDebugUnitTest` on every push
  and pull request, and publishes the screenshots to the `screenshots` branch on pushes to `main`.
- `app/src/androidTest/.../LostFoundFlowTest.kt`: instrumented UI tests that start at the list and tap through
  the real Intents between the four Activities: the list rows, the returned checkbox, details, adding an item,
  title and id validation, editing every field (the id too), delete, and back navigation.
- The UI tests run on your own emulator or phone (see below). They passed 8 of 8 on an API 34 emulator in
  GitHub Actions before that emulator job was removed from the repo.

### Run the UI tests yourself
The UI tests need a running emulator or a phone with USB debugging on (Android 8.0, API 26, or newer).
Each test resets the in-memory items to the three samples, so they can run in any order.
- **Android Studio:** open `app/src/androidTest/java/com/example/lostfound/LostFoundFlowTest.kt`, pick the
  emulator or phone in the device list, and press the green ▶ next to the class (all tests) or a test.
- **Terminal:** with one device connected (`adb devices` lists it), run
  ```
  ./gradlew connectedDebugAndroidTest
  ```
  The HTML report (`index.html`) is under `app/build/reports/androidTests/connected/`. Gradle installs the
  app and the test app, runs the tests and uninstalls both at the end.

## Submission
Public repo, tag `a2` on the submitted commit, link on the course Moodle. See [AI_DECLARATION.md](AI_DECLARATION.md).
