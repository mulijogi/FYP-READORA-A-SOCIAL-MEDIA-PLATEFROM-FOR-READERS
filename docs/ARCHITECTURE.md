# READORA Architecture Overview

## Purpose

READORA is a Flutter mobile application for a reader-focused social community. This document describes the intended high-level boundaries of the application. It is not a substitute for a source-code audit.

## High-level components

1. **Presentation layer** — screens and reusable UI for authentication, book discovery, profiles, social activity, messaging, and author-facing features.
2. **Application/state layer** — GetX-based state and navigation patterns used by the application.
3. **Backend integration layer** — Firebase-backed authentication, document data, and file storage.
4. **External configuration** — Firebase project configuration and Android build configuration.

## Conceptual request flow

```text
User interaction
      |
      v
Flutter screen / widget
      |
      v
Controller or application state (GetX)
      |
      v
Feature data operation / Firebase SDK
      |
      +---- Firebase Authentication
      +---- Cloud Firestore
      +---- Firebase Storage
      |
      v
State update and UI feedback
```

The diagram is conceptual. Confirm the actual controller, repository, and service boundaries from the current source before refactoring.

## Feature domains

- Identity and registration
- Reader and author profiles
- Book catalogue and discovery
- Social posts and interactions
- Chat and conversations
- Author dashboard and book management

## Engineering guidance

- Keep widgets focused on presentation.
- Keep validation and feature logic out of large UI build methods where practical.
- Handle loading, empty, success, and error states explicitly.
- Avoid exposing Firebase credentials or private configuration in source control.
- Apply least-privilege Firestore and Storage rules.
- Add tests for authentication, data access, and important user workflows.

## Verification still required

The exact folder structure, controller names, dependency versions, navigation graph, and service boundaries must be confirmed against the checked-out source. Do not treat this conceptual overview as a verified code map.
