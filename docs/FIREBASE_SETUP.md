# Firebase Setup and Data Model

## 1. Firebase products used

The source code references these Firebase services:

- **Firebase Authentication** for email/password account creation and sign-in.
- **Cloud Firestore** for application records and real-time updates.
- **Firebase Storage** for user-uploaded media and shared files.
- **Firebase Trigger Email extension (optional flow):** the registration controller writes email jobs to a Firestore `mail` collection. This requires the extension and its configuration; adding a document alone does not send an email.

## 2. Configure your own Firebase project

1. Create a Firebase project or select one you are authorized to administer.
2. Register each platform you intend to build (Android, iOS, web, etc.).
3. Enable Email/Password in Authentication.
4. Create a Cloud Firestore database.
5. Enable Firebase Storage if using upload and chat attachment features.
6. Configure the Firebase Trigger Email extension if you intend to use the email OTP workflow.
7. Generate platform configuration with FlutterFire CLI, preserving the path imported by the app:

```bash
dart pub global activate flutterfire_cli
flutterfire configure --out=lib/screens/firebase_options.dart
```

The app imports `DefaultFirebaseOptions` from `lib/screens/firebase_options.dart`. If you change this location, update the import in `lib/main.dart` too.

## 3. Firestore collections observed in source

The following names are referenced by current controllers. This is a code-derived inventory, not a complete production schema.

| Collection / path | Purpose observed in code |
|---|---|
| `users/{uid}` | User profile, username, email, role and profile metadata |
| `users/{uid}/friends` | User's friend records |
| `users/{uid}/genreInteractions` | Genre interaction scores for recommendations |
| `users/{uid}/postInterests` | Keyword interaction scores for recommendations |
| `users/{uid}/Books->reading` | Reading list |
| `users/{uid}/Books->PlanToRead` | Plan-to-read list |
| `users/{uid}/Books->Finished` | Finished books list |
| `books/{bookId}` | Book catalogue and uploaded book records |
| `posts/{postId}` | Social posts and engagement metadata |
| `chat_rooms/{roomId}` | Chat room metadata |
| `chat_rooms/{roomId}/messages/{messageId}` | Message records |
| `chat_rooms/{roomId}/posts/{postId}` | Shared post records in chat |
| `mail/{mailId}` | Email extension queue, if the Trigger Email extension is configured |

Fields may vary between features and older records. Validate actual documents in the Firebase Console before applying migrations or restrictive rules.

## 4. Security requirements

- Start with deny-by-default Firestore and Storage rules; grant only the minimum access needed for each authenticated user and feature.
- Verify that a user can read or modify only their own private profile data and permitted shared records.
- Restrict book uploads and file paths to authorized users and validate file size/type.
- Protect chat room membership and ensure only room participants can read or write messages.
- Restrict the `mail` collection so untrusted clients cannot send arbitrary email. Prefer a trusted server-side workflow for sensitive email operations.
- Never put service-account JSON files, private keys, SMTP passwords, or privileged server credentials in the Flutter app or repository.
- Review Firebase rules before deploying. The app's client-side checks are not a security boundary.

No Firestore or Storage rules file was identified at the repository root during this documentation pass. Add and test explicit rules before production deployment.

## 5. OTP implementation note

The registration controller includes an OTP screen and helper methods that queue an email through the `mail` collection. However, the active `checkUsernameAndSendOtp()` path currently proceeds directly to `registerUser()` after validation, with a code comment indicating OTP is bypassed. Therefore, OTP verification is not currently enforced by the active registration flow. Track this in the related GitHub issue and test it before describing email verification as a completed security feature.
