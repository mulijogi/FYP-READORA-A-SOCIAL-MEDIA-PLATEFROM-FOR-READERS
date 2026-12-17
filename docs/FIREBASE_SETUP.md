# Firebase Setup and Data Model

## Firebase project

The development notes for READORA identify the Firebase project as `readora-8cc74` and the Android application ID/package as `readora.r12`. Verify both values in the current Firebase console and Android Gradle configuration before building or deploying.

## Setup checklist

1. Open the Firebase project used by the application.
2. Register the Android app using the exact application ID from the Android Gradle configuration.
3. Add the generated Android Firebase configuration file to the Flutter Android app at the location required by the current Firebase setup.
4. If the project uses FlutterFire CLI, run its configuration process and verify the generated `firebase_options.dart` file. Do not create or guess this file manually.
5. Enable only the Firebase products actually used by the application.
6. Install dependencies listed in `pubspec.yaml` with `flutter pub get`.
7. Confirm Authentication providers, Firestore database, and Storage configuration in the Firebase console.
8. Test with non-production accounts and data before release.

## Data domains

The following are logical data domains reflected in the READORA feature scope. They are not a verified list of Firestore collection IDs or field names:

| Domain | Purpose |
|---|---|
| User profiles | Reader/author profile information |
| Books | Book catalogue and discovery |
| Posts | Reader-created social content |
| Interactions | Likes and comments |
| Conversations | Chat and message history |
| Author content | Author profile and book-management data |

Before querying, migrating, or changing rules, inspect the actual Firestore reads/writes in the source code and record the exact collection paths, document IDs, fields, types, and relationships here.

## Security checklist

- Never commit service-account private keys, private certificates, passwords, or production secrets.
- Treat Firebase client configuration as public client configuration; enforce access through Security Rules, not secrecy.
- Require authentication for private user data.
- Validate ownership before allowing profile, post, book, or message updates.
- Restrict Storage uploads by authenticated user, path, file size, and allowed content type as appropriate.
- Do not use permissive test rules in production.
- Test both allowed and denied access cases with the Firebase Emulator Suite or Rules testing tools.

## Data dictionary template

Complete this table from verified source code and the live schema:

| Collection path | Document purpose | Key fields | Access rule |
|---|---|---|---|
| To be verified | To be verified | To be verified | To be verified |

## Operational notes

Keep separate development and production Firebase environments where feasible. Document any required indexes, Storage paths, Authentication providers, and deployment steps once they have been verified.
