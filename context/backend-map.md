# Backend Map

> Living guide to the backend code. Update this file when modules, entities, APIs, security rules, database behavior, or tests change. Keep it accurate and concise; describe implemented behavior separately from planned work.

## Document status

- **Last updated:** YYYY-MM-DD
- **Updated by:** Name or `Codex`
- **Backend status:** Not started / In progress / Working
- **Related project docs:** `project_overview.md`, `architecture.md`, `database_schema.md`, `code-standards.md`, `ai-workflow-rules.md`, `progress-tracker.md`

## Purpose and boundaries

- **What this backend does:** TODO
- **Clients:** React web frontend; Capacitor Android client later.
- **Responsibilities:** REST APIs, authentication-token verification, authorization, validation, business rules, database access, and trusted access to private files.
- **What belongs in the frontend instead:** Display, interaction, and client-side usability checks. The backend remains authoritative for data and permissions.

## Technology and commands

| Item | Current value |
|---|---|
| Language / runtime | Java 21 |
| Framework | Spring Boot |
| Build tool | Maven |
| Data access | Spring Data JPA / Hibernate; explicit SQL where needed |
| Database | PostgreSQL (Supabase) |
| Schema migrations | Flyway |
| Test tools | TODO |
| Run locally | TODO |
| Run checks/tests | TODO |
| Build package | TODO |

## Package and module map

| Package / path | Role | Main classes |
|---|---|---|
| TODO | TODO | TODO |

## Domain model and entities

List important persisted entities and their relationships. Keep detailed columns and constraints in `database_schema.md` and Flyway migrations.

| Entity / table | Java class | Responsibility | Key relationships | Important rules |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## API endpoints

Document the public API contract. Include the method, path, authorization, and response behavior; link request/response DTOs or their files.

| Feature | Method and path | Controller method | Auth / permission | Request DTO | Response | Main errors |
|---|---|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO | TODO | TODO |

## Services and business rules

| Service / class | File | Responsibility | Rules / transactions it owns | Called by |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## Authentication, authorization, and tenant isolation

- **Token issuer and verification:** TODO
- **How the authenticated owner is matched to a business account:** TODO
- **How branch/library access is checked:** TODO
- **Tenant isolation safeguards in database queries/foreign keys:** TODO
- **Public endpoints and protections (for example, QR registration/attendance):** TODO
- **Never trust a library ID, role, or owner identity supplied only by the client:** Verify access on the backend.

## Validation and error responses

- **Request validation approach:** TODO
- **Standard error response shape:** TODO
- **Important domain errors and HTTP status codes:** TODO
- **Logging rules for personal data, tokens, and file URLs:** TODO

## Database and transaction behavior

- **Migration location and naming convention:** TODO
- **How migrations are run locally:** TODO
- **Important indexes/constraints:** TODO
- **Transactions and locking rules:** TODO
- **Time handling:** Store event instants in UTC; use each library's time zone for local dates and recurring shift times.
- **Backup / restore notes:** TODO

## External services and background work

| Service / job | Purpose | Integration class / path | Retry / failure behavior | Configuration variable names |
|---|---|---|---|---|
| Supabase Auth | Verify owner tokens | TODO | TODO | TODO |
| Tigris | Private student files | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO | TODO |

## Tests

List meaningful test classes/suites and what they protect. Update this section when tests are added, moved, or removed.

| Test class / file | Type | What it verifies | How to run |
|---|---|---|---|
| TODO | Unit / repository / integration / API | TODO | TODO |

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
