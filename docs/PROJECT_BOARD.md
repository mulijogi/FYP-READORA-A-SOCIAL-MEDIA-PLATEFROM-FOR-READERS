# READORA Issue Tracker and Kanban Plan

This document is a repository-side planning view. It does not claim that a GitHub Projects board has been created.

## Workflow columns

- **To Do** — issue is open and work has not started.
- **In Progress** — active implementation or investigation is underway.
- **Done** — acceptance criteria are met, tests are recorded, and the issue is closed.

## Current issue register

All nine issues were open when this documentation was prepared. They are preserved as open; no work completion is assumed.

| Issue | Work area | Current status | Link |
|---|---|---|---|
| #1 | Email OTP verification | To Do | [Issue #1](../issues/1) |
| #2 | Book discovery and genre filtering | To Do | [Issue #2](../issues/2) |
| #3 | Social posts and interactions | To Do | [Issue #3](../issues/3) |
| #4 | User profiles and reader/author navigation | To Do | [Issue #4](../issues/4) |
| #5 | Author dashboard and book management | To Do | [Issue #5](../issues/5) |
| #6 | Real-time chat and messaging | To Do | [Issue #6](../issues/6) |
| #7 | Firebase data management and error handling | To Do | [Issue #7](../issues/7) |
| #8 | UI consistency and responsiveness | To Do | [Issue #8](../issues/8) |
| #9 | Testing and release readiness | To Do | [Issue #9](../issues/9) |

## Issue hygiene

For each issue:

- Keep the description focused on one feature or improvement area.
- Use checklists for actionable tasks and measurable acceptance criteria.
- Add a bug label only when a reproducible defect is confirmed.
- Record environment, steps to reproduce, expected result, and actual result for bugs.
- Move work to In Progress only when implementation or investigation actually begins.
- Close only after acceptance criteria and verification are complete.

## Suggested labels

Use or create a consistent label set in GitHub:

- `bug` — confirmed defect
- `enhancement` — improvement or new capability
- `documentation` — documentation-only work
- `testing` — test coverage or verification
- `firebase` — Firebase integration or rules
- `ui` — presentation and usability
- `in progress` — active work (or use the Projects status field instead)

## GitHub Projects setup

Recommended board name: **READORA Development Board**

Create a GitHub Project (Projects → New project → Board), add the repository's nine issues, and configure a single-select Status field with **To Do**, **In Progress**, and **Done**. Map the existing open issues to **To Do** initially. Update the status as work actually progresses.

This file is a fallback planning register; it is not a substitute for the live interactive Projects board.
