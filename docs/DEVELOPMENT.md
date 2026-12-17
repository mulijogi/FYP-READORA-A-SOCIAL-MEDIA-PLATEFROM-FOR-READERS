# Development and Testing Guide

## Local development

1. Install a compatible Flutter SDK and platform toolchain.
2. Clone the repository and open its root folder.
3. Run `flutter pub get`.
4. Configure Firebase as described in [FIREBASE_SETUP.md](FIREBASE_SETUP.md).
5. Run the app with `flutter run -t lib/main.dart`.

## Useful commands

```bash
flutter doctor
flutter pub get
flutter analyze
flutter test
flutter test integration_test
flutter run -t lib/main.dart
```

Run commands from the repository root (the folder containing `pubspec.yaml`).

## Test layout

- `test/`: unit and widget tests.
- `test/unit/`: controller-focused unit tests.
- `integration_test/`: app-level integration flows.

Tests involving Firebase should use the configured mocks/emulators or a dedicated test Firebase project. Never run destructive test operations against production user data.

## Before opening a pull request

- [ ] App builds on the target platform.
- [ ] `flutter analyze` has been reviewed.
- [ ] Relevant unit/widget/integration tests pass.
- [ ] Firebase behavior is tested with a non-production project.
- [ ] No secrets, personal data, or production credentials are included.
- [ ] Documentation is updated when behavior or setup changes.
- [ ] Screenshots are attached only when genuine screenshots are available and approved.

## Known verification boundaries

This documentation update inspects repository source and metadata; it does not execute Flutter builds or Firebase integration tests. Treat test/build status as unverified until run in a configured development environment.
