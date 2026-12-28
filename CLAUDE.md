# CLAUDE.md: Lost & Found App (A2)

Rules for the coding agent in this repo. Read SPEC.md first; it is the source of truth for behaviour.

## Stack
- Kotlin, Jetpack Compose, Material 3 (`androidx.compose.material3`). Icons from
  `androidx.compose.material:material-icons-core` are allowed; nothing else from `androidx.compose.material`.
- No XML layouts, no View Binding, no `findViewById`, no Fragments.
- One `ComponentActivity` per screen, each calling `setContent` with a `Scaffold` and a `TopAppBar`.
- No Navigation Compose and no ViewModel yet (A3). No Room, no network (A4).
- Package `com.example.lostfound`. minSdk 26, compileSdk and targetSdk 35, Java 17.
- Gradle Kotlin DSL; every version lives in `gradle/libs.versions.toml`.

## Structure
- `data/`: pure Kotlin. `LostItem`, `ItemRepository` (in memory, a `StateFlow<List<LostItem>>`),
  `ItemValidation`. No Android or Compose imports, so everything here is unit tested in `app/src/test`.
- `ui/<screen>/`: one Activity and its composables per screen: `list`, `newitem`, `details`, `edit`.
  Shared form fields in `ui/form/`, theme in `ui/theme/`.
- Each screen has a stateless content composable that takes plain values and lambdas
  (`ItemListContent(items, onItemClick, onReturnedChange, onAddClick)`). The Activity reads the
  repository and passes them in. Paparazzi tests and previews render the content composables.

## Data rules
- One shared repository instance: `ItemRepository.shared`. Never create another one in app code.
- An item's identity is its `key: Long`, assigned by the repository and never changed. The visible `id`
  is just a field the user can edit. Look items up, update and delete them by key, never by id.
- Intents carry only the key, as the `Long` extra `EXTRA_ITEM_KEY`. Never put an item in an Intent.
- The repository replaces the whole list on every change (`StateFlow` of an immutable `List`), so any
  screen that collects it redraws when you come back to it.

## UI rules
- Colours and type from `MaterialTheme` only; `Color(0x…)` only in `ui/theme/Color.kt`.
- Every user-facing string in `res/values/strings.xml` with its Hebrew in `res/values-iw/strings.xml`.
- `start`/`end`, never `left`/`right`. Touch targets at least 48 dp.
- `LazyColumn` items get `key = { it.key }`.
- Form text survives rotation (`rememberSaveable`).

## Don't
- Don't add libraries that are not in the version catalog without asking.
- Don't put validation or list logic in composables; it goes in `data/` with a test.
- Don't commit secrets, `local.properties`, keystores or build output.
- Don't change SPEC.md acceptance criteria to make code pass.

## Commands
```
./gradlew assembleDebug             # build the APK
./gradlew testDebugUnitTest         # unit tests (and Paparazzi renders)
./gradlew :app:recordPaparazziDebug # write screenshots to app/src/test/snapshots/images
```

## Before you say done
`./gradlew testDebugUnitTest` and `./gradlew assembleDebug` pass (CI runs both on every push), and you
list what still needs a check on the emulator.
