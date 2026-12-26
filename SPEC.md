# SPEC: Lost & Found App, list (A2)

**Course:** Mobile Application Development (681180), Colman College. Assignment 2. A3 and A4 build on this app.

## What it is
A simple lost and found board on one Android phone. People report items they lost or found, see every
reported item in a list, and mark an item as returned when it is back with its owner.

## Data
An item has:

| Field | Type | Notes |
|---|---|---|
| title | text | Required. What the item is ("Black umbrella"). |
| id | text | Required. The item's visible id ("LF-1001"). Editable, so it is **not** used as the item's identity. Two items cannot share an id. |
| contact phone | text | Who to call about the item. Optional. |
| location | text | Where it was lost or found. Optional. |
| returned | yes / no | Starts as no. |

Every item also has an internal **key** that the app assigns once and never changes. Screens find an item by
its key, so editing the visible id keeps the item the same item.

The "database" is a model in memory shared by all screens, as in class. There is no real database: the data
is gone when the app closes. The app starts with three sample items so the list is not empty.

Every item shows the same static picture, a drawable bundled in the project. No camera or gallery yet.

## Screens
Each screen is its own Activity, opened with an `Intent`. An Intent carries only the item's key (a `Long`
extra), never the item object.

1. **Items list** (`MainActivity`, the launcher): a `LazyColumn` with every item. Each row shows the picture,
   the title, the id and a checkbox for the returned status. Tapping the checkbox changes the status at once.
   Tapping the row opens the item's details. An add button opens New item.
2. **New item** (`NewItemActivity`): a form with title, id, contact phone and location, and a Save button.
   Save adds the item (not returned) and goes back to the list. Back leaves without saving.
3. **Item details** (`ItemDetailsActivity`): the selected item's picture and every field, including whether
   it is returned. An edit button opens Edit item for this item.
4. **Edit item** (`EditItemActivity`): the same form, filled in with the item, plus the returned checkbox.
   Every field can be changed, including the id. Save updates the item and goes back to details. Delete
   removes the item and goes back to the list.

## Navigation
- List → (row) Details → (edit) Edit → (save) Details, showing the new values.
- Edit → (delete) back to the list; the deleted item's details screen closes too.
- List → (add) New item → (save) List, with the new item at the end.
- System back and the app bar's back arrow close the current screen.

## Validation
- Title is required. Id is required. An id already used by another item is rejected.
- A rejected Save keeps the form open and shows the error under the field.

## Look and feel
- Jetpack Compose and Material 3 only. Each screen is a `Scaffold` with a `TopAppBar`.
- Colours and type from the app's Material 3 theme, light and dark.
- Strings in resources, in English and Hebrew.

## Out of scope (A3 and A4)
A real database, the camera or gallery, Navigation Compose and ViewModels, login, the cloud.

## Acceptance
1. The list shows every item with its picture, title, id and returned checkbox.
2. Tapping a checkbox flips that item's returned status; the details screen shows the same status.
3. Tapping a row opens the details of exactly that item.
4. Saving a new item with a title and an id adds it to the list; without a title, or with an id another
   item uses, nothing is saved and an error is shown.
5. On Edit, every field can be changed, the id too; after Save, the list and details show the new values
   and the item is still the same item (its key did not change).
6. Delete removes the item from the list and returns to the list.
7. Each screen is a separate Activity opened with an Intent that carries the item's key.
8. `./gradlew assembleDebug` and `./gradlew testDebugUnitTest` pass on a clean clone.
