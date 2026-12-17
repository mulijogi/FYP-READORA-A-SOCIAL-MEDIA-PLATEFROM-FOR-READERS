# Contributing to READORA

Thank you for helping improve READORA.

## Workflow

1. Check the [open issues](https://github.com/mulijogi/FYP-READORA-A-SOCIAL-MEDIA-PLATEFROM-FOR-READERS/issues) before starting work.
2. For a substantial change, create or discuss an issue first.
3. Create a focused branch from the current default development branch.
4. Keep changes scoped and follow the existing Flutter/GetX conventions.
5. Run `flutter analyze` and relevant tests.
6. Open a pull request and describe the change, testing performed, and any limitations.

## Branch naming

Suggested patterns:

- `feature/short-description`
- `fix/short-description`
- `docs/short-description`

## Commit messages

Use clear, action-oriented messages, for example:

- `docs: improve project setup guide`
- `fix: handle empty book search results`
- `feat: enforce email OTP verification`

## Code and security

- Do not commit API secrets, service-account files, passwords, signing keys, or production user data.
- Do not weaken Firebase rules to make a test pass.
- Handle loading, empty, and error states in user-facing flows.
- Add or update tests for behavior changes.
- Avoid unrelated formatting or refactoring in focused pull requests.

## Pull request checklist

Use the repository pull request template and link the issue being addressed.
