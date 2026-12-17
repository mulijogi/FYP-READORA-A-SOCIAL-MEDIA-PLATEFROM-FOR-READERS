# READORA User Workflows

This document describes the main user journeys at a functional level. Exact screen names and behavior can vary with the current implementation. Check the application source and open GitHub issues before treating a planned step as implemented.

## 1. Account registration and sign-in

1. A visitor opens the authentication screens.
2. The visitor enters the requested account details.
3. The app validates the form and submits account creation/sign-in through Firebase Authentication.
4. The app loads the associated profile data from Cloud Firestore and routes the user into the application.

**Important:** Email OTP verification is not enforced in the active registration path yet. Track the planned work in [Issue #1](../issues/1).

## 2. Reader and author profiles

1. A signed-in user views their profile.
2. Profile information is loaded from the user's Firestore record.
3. The user navigates to relevant reader or author areas based on the account role and available app navigation.
4. Profile changes are submitted and reflected in the profile experience.

Related tracking: [Issue #4](../issues/4) and [Issue #5](../issues/5).

## 3. Discovering books

1. A reader opens the book discovery area.
2. The reader browses the available catalogue.
3. The reader can use genre filters and book search to narrow the catalogue.
4. The app displays matching books or an empty state when no results are available.
5. The reader opens a book to view its details and available reading actions.

Book search improvement remains open in [Issue #2](../issues/2).

## 4. Reading lists

Readers can organize books into the available reading states, such as Reading, Plan to Read, and Finished. The app stores the relevant records in Firestore under the user's reading data. Confirm the current screen behavior and document shape in source before making data migrations.

## 5. Social posts and interactions

1. A signed-in user opens the social feed.
2. The user creates a reading-related post.
3. The app submits the post and displays it in the feed.
4. Other users can interact with available post actions, such as likes and comments.
5. The app presents feedback when an operation fails.

Related tracking: [Issue #3](../issues/3).

## 6. Reader connections

1. A user searches for other readers.
2. The user opens a profile and can use the available connection or friend-request actions.
3. The app updates the relevant relationship records and displays the resulting state.

## 7. Messaging

1. A user opens the conversation list.
2. The user selects an existing conversation or starts one through the available app flow.
3. The app loads conversation messages from Firestore.
4. New messages and supported attachments are displayed in the conversation.
5. The app provides feedback for loading or sending failures.

Related tracking: [Issue #6](../issues/6).

## 8. Author book management

1. An author opens the author dashboard.
2. The author views their profile and book-management areas.
3. The author uses the available upload or edit actions.
4. Book information and supported media are stored using the configured Firebase services.

Related tracking: [Issue #5](../issues/5).

## 9. Notifications and reminders

The app includes notification and reminder areas. Their behavior may depend on device permissions, local scheduling, and Firebase data. Test on the target platform before relying on notification delivery.

## Verification notes

- This is a high-level workflow guide, not a substitute for end-to-end test evidence.
- Firebase configuration and security rules must be reviewed for the target environment.
- Release-readiness checks are tracked in [Issue #9](../issues/9).
- UI consistency and responsive layout work is tracked in [Issue #8](../issues/8).
