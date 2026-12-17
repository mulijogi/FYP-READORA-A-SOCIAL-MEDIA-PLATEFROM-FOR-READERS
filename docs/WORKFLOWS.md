# READORA Application Workflows

This document records the principal workflows represented by the project's feature scope. Screen names and exact navigation steps should be updated after checking the current application build.

## 1. Registration and sign-in

1. User opens the authentication area.
2. User enters the required registration or sign-in details.
3. The application communicates with the configured Firebase Authentication provider.
4. The application handles success, validation errors, and authentication failures.
5. If email OTP is enabled in a future implementation, registration must not be considered verified until the code has been validated.

**Status note:** GitHub Issue #1 tracks email OTP as a planned enhancement, not as a confirmed implemented feature.

## 2. Book discovery

1. Reader opens book discovery.
2. Reader browses the catalogue or searches by query.
3. Reader selects a genre filter where available.
4. The application retrieves matching book data.
5. Loading, empty, and failure states should be presented clearly.

Tracked by Issue #2.

## 3. Social posts and interactions

1. Reader opens the community feed.
2. Reader views available posts.
3. Reader creates a reading-related post where supported.
4. Reader interacts with posts using available actions.
5. The application reflects successful updates and reports failures.

Tracked by Issue #3.

## 4. Profiles and reader/author navigation

1. User opens their profile.
2. Profile information is loaded.
3. User navigates to the appropriate reader or author experience.
4. Missing profile values and failed loads are handled gracefully.

Tracked by Issue #4.

## 5. Author dashboard and book management

1. Author opens the author-facing dashboard.
2. Author reviews profile and book-management areas.
3. Author performs supported management actions.
4. The application validates and reports the result.

Tracked by Issue #5.

## 6. Chat and messaging

1. User opens a conversation.
2. The application loads conversation history.
3. User sends a message.
4. The conversation view updates when new messages are received.
5. Loading and delivery failures are communicated.

Tracked by Issue #6.

## 7. Firebase-backed operations

Feature workflows use Firebase-backed services where configured. Data access must follow the project's actual Security Rules and ownership model. See [Firebase setup](FIREBASE_SETUP.md).

Tracked by Issue #7.

## 8. UI consistency and release checks

The UI review covers typography, spacing, responsive behavior, shared controls, and accessible loading/error/empty states. Release checks should cover authentication, discovery, social interactions, reader/author flows, Firebase integration, and Android builds.

Tracked by Issues #8 and #9.
