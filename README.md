# READORA — A Social Platform for Readers

READORA is a Flutter-based social reading application that brings book discovery, reading progress, reader communities, and social interaction into one place. It is designed for readers and authors who want to discover books and connect with other people who enjoy reading.

> **Project status:** Academic / final-year project. Features and setup may vary by platform. See the open GitHub Issues for planned improvements and known work items.

## Core features

- **Authentication and profiles:** Firebase Authentication-based accounts, profile information, and reader/author role selection.
- **Book discovery:** Browse books, search by title/author/ISBN, and filter by genre.
- **Reading lists:** Organize books into Reading, Plan to Read, and Finished lists.
- **Author book uploads:** Upload and manage book information through the application.
- **Social feed:** Create posts and interact with community content.
- **Reader connections:** Search for readers, manage friend requests, and view profiles.
- **Messaging:** One-to-one and group conversations, including support for sharing media and files.
- **Recommendations:** Suggested books, posts, and users based on available profile preferences and interactions.
- **Notifications and reminders:** In-app notifications and reading-related reminders.
- **Reading support:** Book details, PDF viewing, audio-related functionality, and an AI-assisted book panel.

Some capabilities depend on Firebase configuration, permissions, and external services. Review the code and configure your own Firebase project before running the app.

## Technology stack

| Area | Technologies |
|---|---|
| App framework | Flutter, Dart |
| State management / navigation | GetX |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| File and image storage | Firebase Storage |
| Local storage | GetStorage |
| UI and utilities | Material, Google Fonts, flutter_svg |
| Media and documents | image_picker, file_picker, just_audio, flutter_sound, PDF viewers |
| Location and maps | geolocator, flutter_map, latlong2 |
| Testing dependencies | flutter_test, integration_test, mocktail, fake_cloud_firestore, firebase_auth_mocks |

The dependency list in [pubspec.yaml](pubspec.yaml) is the source of truth for package versions.

## Repository structure

```text
.
├── android/                  # Android platform project
├── assets/                   # App images, icons, logos and other assets
├── ios/                      # iOS platform project
├── integration_test/         # End-to-end / integration tests
├── lib/
│   ├── main.dart             # Application entry point
│   ├── screens/              # Authentication and app feature screens
│   ├── utils/                # Shared UI and utility components
│   └── screens/firebase_options.dart
├── test/                     # Unit and widget tests
├── docs/                     # Project and setup documentation
├── pubspec.yaml              # Flutter dependencies and asset declarations
└── firebase.json             # FlutterFire project configuration metadata
```

Feature screens generally follow a screen/controller organization. GetX is used for reactive state and navigation, while Firebase services are accessed by feature controllers.

## Getting started

### Prerequisites

- Flutter SDK compatible with the Dart constraint in `pubspec.yaml` (Dart `>=3.3.2 <4.0.0`)
- Android Studio or VS Code with Flutter and Dart extensions
- Android SDK for Android development (or the relevant platform toolchain)
- A Firebase project that you are authorized to use
- FlutterFire CLI for configuring Firebase for your own project

Check your installation:

```bash
flutter --version
dart --version
flutter doctor
```

### 1. Clone the repository

```bash
git clone https://github.com/mulijogi/FYP-READORA-A-SOCIAL-MEDIA-PLATEFROM-FOR-READERS.git
cd FYP-READORA-A-SOCIAL-MEDIA-PLATEFROM-FOR-READERS
```

### 2. Install dependencies

```bash
flutter pub get
```

### 3. Configure Firebase

Do not rely on another developer's Firebase project for your own deployment. Create or select a Firebase project, register the platforms you intend to run, and enable the Firebase products used by the app.

The current entry point imports Firebase options from `lib/screens/firebase_options.dart`. If you regenerate the configuration with FlutterFire CLI, keep that import path consistent:

```bash
dart pub global activate flutterfire_cli
flutterfire configure --out=lib/screens/firebase_options.dart
```

Enable and configure at least the Firebase products required by your chosen features:

- Firebase Authentication (email/password sign-in)
- Cloud Firestore
- Firebase Storage
- If using the email-extension OTP flow, configure the Firebase Trigger Email extension and its authorized mail collection/rules.

Review [Firebase setup](docs/FIREBASE_SETUP.md) before running. Never commit service-account private keys, server credentials, or API secrets. Firebase client configuration files are not a substitute for securing Firestore and Storage with proper rules.

### 4. Run the application

The repository's current entry point is `lib/main.dart`:

```bash
flutter run -t lib/main.dart
```

Select an available emulator or connected device when prompted.

### 5. Run tests

```bash
flutter test
flutter test integration_test
```

Some tests may require Firebase mocks, emulator configuration, or a configured device. A successful dependency install does not by itself confirm that every app flow works.

## Documentation

- [Architecture overview](docs/ARCHITECTURE.md)
- [Firebase configuration and data model](docs/FIREBASE_SETUP.md)
- [Development and testing guide](docs/DEVELOPMENT.md)
- [Contribution guidelines](CONTRIBUTING.md)
- [Project work board](docs/PROJECT_BOARD.md)

## Current implementation notes

- The registration controller contains OTP-related code and an OTP screen, but the current registration path calls `registerUser()` directly after validation. Email OTP verification should therefore be treated as **not enforced in the active registration flow** until the flow is connected and tested end to end.
- Features that use Firebase require valid project configuration and appropriate security rules.
- Screenshots are intentionally not included because verified app screenshots were not supplied for this repository update.

## Issue tracking

Please report reproducible defects through the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) template and propose enhancements through the [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md) template. Existing work items are listed in [GitHub Issues](https://github.com/mulijogi/FYP-READORA-A-SOCIAL-MEDIA-PLATEFROM-FOR-READERS/issues).

## Team and academic use

READORA was developed as a collaborative academic project. Please add or update contributor names and acknowledgements only with the team's agreement.

## License

No license has been declared in this repository. Unless a license is added, do not assume that the code is available for reuse, redistribution, or commercial use.
