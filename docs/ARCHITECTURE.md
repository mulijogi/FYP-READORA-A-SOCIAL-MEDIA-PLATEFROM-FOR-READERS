# READORA Architecture Overview

## 1. System overview

READORA is a Flutter mobile application. The current entry point is `lib/main.dart`. Startup initializes Flutter bindings, Firebase, GetStorage, and the reminder service before launching a GetX `GetMaterialApp`.

The application uses a feature-oriented screen/controller structure. UI screens live under `lib/screens/`, controllers coordinate user actions and data access, and shared UI helpers are under `lib/utils/`.

## 2. High-level architecture

```text
Flutter UI (screens / widgets)
          |
          v
GetX Controllers (state + feature workflows)
          |
          +--------------------+
          |                    |
          v                    v
Firebase Authentication   Cloud Firestore
                               |
                               +--> Firebase Storage
          |
          v
Local utilities (GetStorage, reminders, device permissions)
```

This is a logical overview based on the current source tree; it is not a formal layered architecture or a guarantee that every feature is fully isolated.

## 3. Main feature areas

| Feature area | Source location (representative) | Responsibility |
|---|---|---|
| Authentication | `lib/screens/Authentication/` | Registration, login, password recovery |
| Book discovery and reading | `lib/screens/Books/` | Book browsing, filtering, details, reader, uploads |
| Home and social feed | `lib/screens/Dashboard/Home/`, `lib/screens/Post/` | Feed, posts, comments and sharing |
| Profiles and connections | `lib/screens/Dashboard/Profiles/`, `Searchfriend/`, `Friendreq/` | Profile data, friend discovery and requests |
| Messaging | `lib/screens/ChatList/`, `lib/screens/Chats/`, `lib/screens/Group_chat/` | Conversation lists and messages |
| Recommendations | `lib/screens/Recommendations/` | Suggested books, posts and users |
| Reminders and notifications | `lib/screens/Reminders/`, `lib/screens/Dashboard/Notifications/` | Reminders and notification flows |
| Shared utilities | `lib/utils/` | Colors, loading, snackbars, reusable UI helpers |

## 4. State management and navigation

GetX is used for reactive state (for example, observable values) and application navigation. Controllers commonly extend `GetxController`. The route table and app theme are configured in `lib/main.dart`.

## 5. Backend responsibilities

- **Firebase Authentication:** account creation and sign-in.
- **Cloud Firestore:** user profiles, books, posts, social relationships, chat data, recommendations and related app records.
- **Firebase Storage:** uploaded images, chat media, audio and files.
- **GetStorage:** local key-value persistence.
- **Device/platform plugins:** file picking, image picking, notifications, location and audio capabilities.

## 6. Design and maintenance notes

- Keep UI rendering separate from asynchronous data workflows where practical.
- Prefer typed models for Firestore documents as the codebase evolves.
- Centralize repeated Firebase access and error handling.
- Dispose stream subscriptions and controllers when their owning feature is closed.
- Add unit/widget tests for controller behavior and integration tests for critical user journeys.
- Keep secrets and privileged credentials out of the mobile client and Git history.
