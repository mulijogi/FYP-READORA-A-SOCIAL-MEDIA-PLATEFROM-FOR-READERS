# READORA — A Social Media Platform for Readers

READORA is a Flutter-based mobile application developed as a COMSATS University Final Year Project. It is designed to bring readers together through book discovery, reader profiles, social posts, and reader-focused community features.

> **Project status:** Academic project / ongoing improvement. The GitHub Issues describe planned enhancements and verification work; they should not be interpreted as proof that every listed feature is already complete.

## Project overview

READORA aims to provide a shared space where readers can discover books, connect with other readers, share reading-related posts, and access author-oriented features.

## Planned and tracked capabilities

The repository's issue tracker currently covers these areas:

- Email OTP verification during registration
- Book discovery, search, and genre filtering
- Social posts, likes, and comments
- User profiles and reader/author navigation
- Author dashboard and book management
- Real-time chat and messaging
- Firebase data management and error handling
- Consistent, responsive user interface
- Application testing and release readiness

See [GitHub Issues](https://github.com/mulijogi/FYP-READORA-A-SOCIAL-MEDIA-PLATEFROM-FOR-READERS/issues) for the current implementation and verification status of each item.

## Technology

The project is built as a Flutter mobile application and uses Firebase services for backend capabilities. The project work has also used GetX for application state/navigation. Exact package versions and enabled Firebase products should be checked in the Flutter project's `pubspec.yaml` and Firebase console before release.

- **Client:** Flutter / Dart
- **Backend services:** Firebase (Authentication, Cloud Firestore and Storage are the project's documented integration areas)
- **State management/navigation:** GetX
- **Development:** Visual Studio Code or Android Studio

## Repository structure

The Flutter application is contained in the repository. Open the directory that contains `pubspec.yaml` as the Flutter project root. Supporting project documentation is maintained in `docs/`.

## Getting started

### Prerequisites

- Flutter SDK compatible with the version used by this project
- Dart SDK bundled with Flutter
- Android Studio or Visual Studio Code
- Android SDK and an Android emulator or physical Android device
- Access to the project's Firebase configuration

Check your installed tools:

```bash
flutter --version
flutter doctor
```

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/mulijogi/FYP-READORA-A-SOCIAL-MEDIA-PLATEFROM-FOR-READERS.git
   ```

2. Open the cloned repository and locate the directory containing `pubspec.yaml`. Open that directory in VS Code or Android Studio.
3. Install dependencies:

   ```bash
   flutter pub get
   ```

4. Configure Firebase for the app. Follow [Firebase setup](docs/FIREBASE_SETUP.md). Do not commit private service-account keys or secrets.
5. Connect an Android device or start an emulator.
6. Run the app. If your checkout uses the screen entry point documented during development:

   ```bash
   flutter run -t lib/screens/main.dart
   ```

   Otherwise, use the entry point configured in the current checkout.

## Firebase and data

Firebase setup guidance, security reminders, and a cautious data-domain overview are available in [Firebase setup and data model](docs/FIREBASE_SETUP.md). Confirm actual collection names and fields against the current Firestore implementation before making migrations or changing security rules.

## Documentation

- [Architecture overview](docs/ARCHITECTURE.md)
- [Firebase setup and data model](docs/FIREBASE_SETUP.md)
- [Application workflows](docs/WORKFLOWS.md)
- [Issue tracker and Kanban plan](docs/PROJECT_BOARD.md)

## Screenshots

Application screenshots have not yet been supplied. No sample or fabricated UI images are displayed here. Add genuine screenshots to a future `docs/screenshots/` folder and update this section when they are available.

## Contributing and issue tracking

This is an academic project repository. Work should be tracked through GitHub Issues. Before changing an existing feature, review the current implementation and update the relevant issue with verified findings, acceptance criteria, and test results.

## Project ownership and copyright

© 2026 Hamza Jaffar. All rights reserved.

This repository is provided for academic review and evaluation. No permission to copy, modify, distribute, publish, sell, reuse, or create derivative works is granted without the author's explicit written permission. Access to this repository does not transfer ownership or grant a licence.

**Author:** Hamza Jaffar
