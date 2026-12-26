# AI declaration: A2 Lost & Found App, list

> **Draft. To be completed by the students before submission.** The "What the AI did" section below was
> written by the AI and states what it did. Everything marked with `_…_` or `____` is for the students to
> write; the declaration and signatures are yours alone.

**Course:** Mobile Application Development (681180), Colman College
**Assignment:** A2, Lost & Found App, list
**Students (pair):** _name, ID_ · _name, ID_

## Tools used
- Claude Code (Anthropic), model Claude Opus 5.5
- _Android Studio version, emulator or phone you tested on_
- _anything else_

## What the AI did
- Read the A2 brief and wrote `SPEC.md` (screens, data, navigation, validation, acceptance) and `CLAUDE.md`
  (stack, structure and rules for the agent), committed before any code.
- Set up the Gradle project: version catalog, Android Gradle Plugin, Compose, Paparazzi, Gradle wrapper.
- Wrote all of the app code: the item model, the in-memory `ItemRepository`, validation, the four Activities
  and their Compose screens, the shared form, the Material 3 theme, English and Hebrew strings, the item
  picture and the launcher icon.
- Wrote the unit tests (repository and validation) and the Paparazzi screenshot tests.
- Wrote the GitHub Actions workflow. The AI had no Android SDK or emulator in its environment, so it checked
  the build and tests only through GitHub Actions, and checked the layout only through the Paparazzi
  screenshots that CI rendered. It did not run the app on an emulator or phone.
- Wrote `README.md`, `REVIEW_LOG.md` (its own mistakes during the build) and this draft.

## What we did
_Fill in: what each of you reviewed, changed, tested on the emulator or a phone, and decided._

## What we verified ourselves, and how
_Fill in: e.g. ran the app on the emulator, went through every acceptance check in SPEC.md, rotated the
phone on the forms, tried Hebrew and dark mode, read every file._

## What we changed after review
_See REVIEW_LOG.md; add your own findings._

## Prompts or sessions we can show
_Where the session history is, if asked._

## Declaration
_Your own statement, in the course's wording, that you can explain every line without the agent._

Signed: __________________  Date: __________

Signed: __________________  Date: __________
