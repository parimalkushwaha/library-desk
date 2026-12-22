# Frontend Map

> Living guide to the frontend code. Update this file when routes, components, data flow, API calls, or tests change. Keep it accurate and concise; it should describe the code that exists, not planned features.

## Document status

- **Last updated:** YYYY-MM-DD
- **Updated by:** Name or `Codex`
- **Frontend status:** Not started / In progress / Working
- **Related project docs:** `project_overview.md`, `architecture.md`, `ui-context.md`, `code-standards.md`, `ai-workflow-rules.md`, `progress-tracker.md`

## Purpose and boundaries

- **What this frontend does:** TODO
- **Who uses it:** TODO
- **What belongs in the backend instead:** Business rules, authorization, and trusted data changes belong in the Spring Boot API.

## Technology and commands

| Item | Current value |
|---|---|
| Framework | React + TypeScript |
| Build/dev tool | Vite |
| Styling | CSS Modules |
| Test tools | TODO |
| Install dependencies | TODO |
| Run locally | TODO |
| Run checks/tests | TODO |
| Create production build | TODO |

## Folder and file map

| Path | Role | Notes |
|---|---|---|
| `src/` | Application source | TODO |
| `src/...` | TODO | Add important folders/files as they are created. |

## Routes and screens

| Route / screen | User and purpose | Main files | Access / important behavior |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

## Components and hooks

List important reusable pieces. Omit trivial presentational components unless their behavior needs explanation.

| Component / hook | File | Responsibility | Inputs / outputs | Used by |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## Data flow and state

- **Server data/cache approach:** TODO
- **Form state and validation:** TODO
- **Shared/client state:** TODO
- **Loading, empty, success, and error states:** TODO
- **Where business rules are enforced:** The backend is authoritative; frontend checks improve usability but do not replace backend validation.

## API integration

Record the frontend's use of backend endpoints. Keep request/response details aligned with the backend API contract.

| Feature | HTTP method and path | API client/function | Request/response types | Auth needed? | Error handling |
|---|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO | TODO |

## Authentication and permissions

- **Sign-in/session approach:** TODO
- **How the access token is attached to API calls:** TODO
- **Protected routes/screens:** TODO
- **Permission checks in the UI:** TODO (The backend remains the source of truth for access control.)

## Forms, validation, and user feedback

| Form / flow | Fields and validation | Success behavior | Failure behavior | Files |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## Responsive behavior and accessibility

- **Mobile-first behavior / breakpoints:** TODO
- **Keyboard and screen-reader considerations:** TODO
- **Known usability/accessibility gaps:** TODO

## Tests

List meaningful tests and what they protect. Update this section when tests are added, moved, or removed.

| Test file / suite | Type | What it verifies | How to run |
|---|---|---|---|
| TODO | Unit / component / integration / end-to-end | TODO | TODO |

## Environment configuration

List variable names and purpose only. Never put secret values in this file.

| Variable | Purpose | Required locally? | Example format (no real secrets) |
|---|---|---|---|
| TODO | TODO | Yes / No | TODO |

## Known issues and follow-up work

- [ ] TODO

## Change log

| Date | Change | Related files / feature |
|---|---|---|
| YYYY-MM-DD | Initial template | — |
