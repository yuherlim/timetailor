# TimeTailor

TimeTailor is a daily scheduling and note-taking app for Android, built with Flutter and Firebase. You plan your day by dragging tasks directly on a timeline, link notes to tasks, and use OCR and AI to turn photos and rough notes into something useful.

It was built as a final-year project for a Degree in Software Engineering (Honours) at Tunku Abdul Rahman University of Management and Technology (TARUMT).

<p align="center">
  <img src="docs/screenshots/drag-to-schedule.gif" alt="Creating a task by tapping a time slot, stretching it, dragging it to a new time, typing a title and saving it" width="320">
</p>

## Features

### Plan your day by dragging
Tap an empty time slot to create a task, drag its edges to change the duration, and long-press it to move it, as in the GIF above. Double-tap an existing task to edit it the same way. Times snap to 5-minute steps, and a task needs only a title, so scheduling takes a few seconds.

<p align="center">
  <img src="docs/screenshots/schedule.png" alt="Day schedule with a lecture and a meeting on the timeline" width="280">
</p>

### Link notes to tasks, and keep a history
Link notes to a task and open them from the task's details. Completed tasks move to a history list, where you can restore them with undo or delete them.

<p align="center">
  <img src="docs/screenshots/task-details.png" alt="Task details with a description and a linked note" width="280">
  &nbsp;&nbsp;
  <img src="docs/screenshots/history.png" alt="Completed tasks with undo and delete buttons" width="280">
</p>

### Turn a photo into text (OCR)
Pick a photo from the camera or gallery and the recognised text is added to the note. Recognition runs on the device with Google ML Kit and works best on printed text.

<p align="center">
  <img src="docs/screenshots/ocr.gif" alt="Creating a note, choosing OCR, picking a photo of a printed lecture slide, and the recognised text appearing in the note" width="320">
</p>

### AI note tools
Three actions powered by Google Gemini. Each result streams into the note under its own heading.

**Summarise** a long note into the key points:

<p align="center">
  <img src="docs/screenshots/ai-summarise.gif" alt="Running Summarise on lecture notes and a summary appearing below them" width="320">
</p>

**Translate** a note to Chinese:

<p align="center">
  <img src="docs/screenshots/ai-translate.gif" alt="Running Translate on meeting notes and a Chinese translation appearing below them" width="320">
</p>

**Improve Content** fixes grammar and turns shorthand into clear sentences:

<p align="center">
  <img src="docs/screenshots/ai-improve.gif" alt="Running Improve Content on a note full of shorthand and grammar mistakes, and a cleaned-up rewrite appearing below it" width="320">
</p>

### Notes and accounts
All notes in one searchable list, with a clean dark theme throughout. Each user signs in with email and password through Firebase Authentication.

<p align="center">
  <img src="docs/screenshots/notes-list.png" alt="List of notes" width="280">
  &nbsp;&nbsp;
  <img src="docs/screenshots/getting-started.png" alt="Getting started screen with login and register buttons" width="280">
</p>

## Tech stack

| Area | Technology |
|---|---|
| App | Flutter 3.24.5, Dart |
| State management | Riverpod (`hooks_riverpod`, `riverpod_generator`), `flutter_hooks` |
| Navigation | `go_router` |
| Backend | Firebase Authentication, Cloud Firestore |
| OCR | Google ML Kit Text Recognition (on-device) |
| AI | Google Gemini API (`google_generative_ai`), model `gemini-flash-lite-latest` |
| Secrets | `envied` (reads `.env` at build time) |

## Project structure

The code under `lib/` is split into layers, and each layer is split by feature (`task_management`, `note_management`, `user_management`, `ocr`, `ai`):

| Folder | Holds |
|---|---|
| `lib/core/` | App-wide config, constants, theme and shared widgets |
| `lib/data/` | Repositories that talk to Firebase, ML Kit and the Gemini API |
| `lib/domain/` | Models, Riverpod providers, use cases and services |
| `lib/screens/` | Screens and their widgets |

## Getting started

### Prerequisites

1. **Flutter 3.24.5** (stable). Newer versions are untested. If you use [fvm](https://fvm.app), the repo's `.fvmrc` already pins this version; put `fvm` in front of every `flutter` and `dart` command below.
2. **Android Studio**, for the Android SDK, an emulator, and its bundled JDK (JDK 17 or 21).
3. An **Android emulator** or a physical Android device. The app was developed and tested on Android only.
4. A **Firebase project** and a **Gemini API key**, set up in the steps below.

### 1. Clone and install dependencies

```bash
git clone https://github.com/yuherlim/timetailor.git
cd timetailor
flutter pub get
```

### 2. Connect Firebase

The Firebase config files are not committed. Create your own:

1. Create a project in the [Firebase console](https://console.firebase.google.com/).
2. Under **Authentication**, enable the **Email/Password** sign-in method.
3. Under **Firestore Database**, create a database. Test mode is fine for local development.
4. Install the [Firebase CLI](https://firebase.google.com/docs/cli) and the FlutterFire CLI, then sign in and configure:

   ```bash
   dart pub global activate flutterfire_cli
   firebase login
   flutterfire configure --platforms=android
   ```

   This writes `lib/firebase_options.dart`, `android/app/google-services.json` and `firebase.json`. All three are gitignored.

### 3. Add a Gemini API key

1. Create a key in [Google AI Studio](https://aistudio.google.com/apikey). The free tier is enough.
2. Copy the template and put your key in it:

   ```bash
   cp .env.example .env
   ```

   ```
   GEMINI_API_KEY=your-gemini-api-key
   ```

`.env` is gitignored.

### 4. Generate code

The Riverpod providers and the `Env` class are generated, and the generated `*.g.dart` files are not committed. Generate them before the first build, and again after you change `.env` or a `@riverpod` provider:

```bash
dart run build_runner build --delete-conflicting-outputs
```

### 5. Run

Start an emulator or connect a device, then:

```bash
flutter run
```

## Build an APK

```bash
flutter build apk --release   # or --debug / --profile
```

The APK is written to `build/app/outputs/flutter-apk/`. To install it on a connected device:

```bash
adb install build/app/outputs/flutter-apk/app-release.apk
```

## Troubleshooting

- **Build fails on missing `*.g.dart` files:** run the code generation step (step 4).
- **Build fails on missing `firebase_options.dart`:** run `flutterfire configure` (step 2).
- **AI actions fail:** check that `.env` holds a valid `GEMINI_API_KEY`, then run step 4 again so the key is compiled in.
- **Other dependency or build errors:** check that you are on Flutter 3.24.5, then clear the build cache:

  ```bash
  flutter clean
  flutter pub get
  ```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Author

**Lim Yu Her**<br>
Degree in Software Engineering (Honours)<br>
Tunku Abdul Rahman University of Management and Technology (TARUMT)
