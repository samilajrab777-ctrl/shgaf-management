# فرقة الشغف | Shagaf Management

An offline-first Flutter application for managing workers' wage reports.

## Technology

- Flutter and Dart
- Provider for state management
- SQLite with sqflite for local storage
- PDF generation and printing
- Arabic RTL interface

## Setup

1. Clone this repository and switch to the `develop` branch.
2. Add the Cairo font files:
   - `assets/fonts/Cairo-Regular.ttf`
   - `assets/fonts/Cairo-Bold.ttf`
3. Run `flutter create . --platforms=android` to generate the Android runner files.
4. Run `flutter pub get`.
5. Run `flutter run`.

## Project structure

Source code is organized by feature, with shared core services, models, and repositories.

## Development

Use the `develop` branch for implementation. The `main` branch is reserved for stable versions.
