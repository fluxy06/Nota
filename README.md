# Nota

A Flutter notes application with local storage, reminders and a dark-theme desktop-style workspace.

## Features

- Create notes with a title and body; pin or mark notes as complete.
- Organize notes by tags for work, personal notes and ideas.
- Set one-time or repeating reminders (daily, weekdays or weekly).
- Store data locally with Drift and SQLite.

## Technology

Flutter · Dart · Drift/SQLite · Riverpod.

## Local development

Install the Flutter SDK and the toolchain for your target platform. From [`notes_app/`](./notes_app):

```bash
flutter pub get
flutter devices
flutter run
```

The UI is under `notes_app/lib/ui/`; the database schema is in `notes_app/lib/data/`. Platform projects are included, but availability of individual features depends on the platform.
