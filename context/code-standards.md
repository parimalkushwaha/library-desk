# Code Standards

These standards apply to the React/TypeScript frontend and Spring Boot/Java backend. Follow the project's `architecture.md` and `ui-context.md` for system boundaries and interface rules.

## General

- Keep modules, components, services, and methods focused on one responsibility.
- Fix the underlying cause of a defect instead of layering on a workaround.
- Keep frontend presentation, API communication, backend business rules, and persistence concerns separate.
- Prefer clear, descriptive names over abbreviations.
- Do not duplicate business rules across controllers or frontend components. The backend is authoritative for business decisions.
- Validate data at every trust boundary. Frontend validation improves usability; backend validation is mandatory and authoritative.
- Do not commit secrets, tokens, credentials, private files, or real student/payment data.
- Do not log passwords, authentication tokens, full identity numbers, private file URLs, or other sensitive personal information.
- Use structured, actionable error messages. Do not expose stack traces, SQL, or internal implementation details to users.
- Add automated tests for implemented business rules and important edge cases, especially payments, enrollment periods, authorization, and seat/locker assignment conflicts.
- Keep tests deterministic: do not depend on real external services, real user data, or live provider credentials.

## TypeScript and React

- Enable TypeScript strict mode throughout the frontend.
- Avoid `any`. Use explicit types, generics, or `unknown` with validation/narrowing. If `any` is unavoidable, keep it narrowly scoped and document why.
- Type API request and response DTOs explicitly. Do not treat unvalidated JSON as trusted application data.
- Keep React components focused and extract reusable UI into shared components when this improves consistency.
- Keep API calls in a dedicated API/client layer rather than embedding fetch logic throughout visual components.
- Represent loading, success, empty, validation-error, and request-failure states explicitly for asynchronous data flows.
- Do not show a mutation as successful until the backend confirms it.
- Use semantic HTML and accessible names; preserve Radix UI keyboard and focus behavior.
- Use ESLint for code-quality rules and Prettier for formatting. Keep configuration consistent across local development and CI.
- Use the CSS Module conventions, tokens, and responsive rules in `ui-context.md`; do not use Tailwind or CSS-in-JS.

## Spring Boot and Java

- Use Java 21 and Maven, with Spring Boot versions and dependencies pinned through the project build configuration.
- Organize backend code by feature (for example, `students`, `seats`, `plans`, `payments`, `attendance`, and `reports`). Keep each feature's API, application/business logic, and persistence code together where practical.
- Keep REST controllers thin: parse HTTP input, invoke application/service logic, and map results to response DTOs.
- Put business rules in service/application classes, not controllers or repository methods.
- Use repositories for persistence operations. Keep complex queries explicit, named, and documented when their behavior is not obvious.
- Use request and response DTOs at API boundaries. Do not serialize JPA entities directly as public responses.
- Use Bean Validation for request constraints and return field-level validation errors using the standard API error shape.
- Use constructor injection; avoid field injection.
- Use `@Transactional` on service operations that must commit or roll back as one unit. Keep transaction boundaries clear and avoid slow external network calls while holding database locks.
- Use database-backed locking and conflict checks for seat/locker assignment operations; never rely on in-memory locks for correctness.
- Use Flyway for schema changes. Do not use Hibernate schema auto-update in production.
- Use Spotless with Google Java Format for consistent Java formatting. Run formatting/lint checks through the documented Maven command and CI.
- Handle errors through centralized exception-to-HTTP mapping so API responses remain consistent.

## API Routes and Contracts

- Use versioned REST endpoints (for example, `/api/v1`) and JSON over HTTPS.
- Validate and parse every request before applying business logic.
- Require a valid Supabase Auth JWT for every owner operation. Public routes are limited to the explicitly designated QR registration and attendance flows.
- Enforce owner-to-library access in the backend before reading or mutating tenant-owned resources. Never trust a library identifier merely because the client supplied it.
- Return a consistent response/error contract. Errors include a stable machine-readable code and a clear user-safe message; validation errors may include field details.
- Use appropriate HTTP status codes, including `409 Conflict` for seat, locker, plan uniqueness, or other state conflicts.
- Paginate list endpoints and enforce a safe maximum page size.
- Do not return database credentials, internal exception details, secrets, or unnecessary sensitive personal data in responses.
- Configure CORS with the explicit allowed frontend origins per environment; do not use wildcard origins with credentialed requests.

## Data, Transactions, and Storage

- PostgreSQL is the source of truth for structured library data. Store object metadata and object keys in the database; store uploaded files in private Tigris buckets.
- Scope tenant-owned data to a library and verify ownership for every backend operation.
- Use parameterized queries or ORM query APIs; never concatenate untrusted input into SQL.
- Use a transaction for multi-step operations that must stay consistent, including assignment conflict checks and payment corrections.
- Preserve financial history: void incorrect payment entries and create correction entries; do not silently overwrite or delete payments.
- Preserve historical plan terms on enrollment records. Archiving a plan prevents future selection but does not break existing references.
- Use explicit enum/status transitions and timestamps for lifecycle events. Never release a seat or locker on expiry without owner confirmation.
- Store instants in UTC. Store calendar dates and recurring local times as local values associated with the library's configured time zone; use the rules in `architecture.md`.
- Validate upload size and actual file type on the backend. Apply image resizing/compression only where it preserves usability and document readability.
- Keep object buckets private. Authorize access before issuing short-lived links or serving files. Delete the old Tigris object when a file is deleted or replaced, and handle cleanup failures so orphan files can be retried.
- Keep development and production credentials, databases, and object-storage buckets separate.

## Styling and UI

- Use CSS Modules for component styles and the shared tokens in `ui-context.md` for colors, spacing, and radius.
- Do not hardcode colors or copy token values into component styles.
- Avoid `!important`, deep selector nesting, and inline style values except for values calculated at runtime (such as chart dimensions).
- Use visible focus indicators and maintain adequate contrast.
- Pair status colors and icons with text; never communicate important state through color alone.
- Keep layouts mobile-first and verify the desktop, tablet, and mobile patterns documented in `ui-context.md`.

## Automated Tests

- Add tests alongside each feature that has meaningful business behavior.
- Frontend tests should cover user-visible behavior and important form validation; avoid tests that only assert implementation details.
- Backend unit tests should cover service-level rules and boundary cases.
- Backend integration tests should cover database queries, Flyway migrations, transactional behavior, authorization, and PostgreSQL-specific locking/constraints where practical.
- Include negative cases, not only successful flows. Examples include overlapping seat assignments, duplicate student-in-shift assignments, duplicate plan fee/duration, expired enrollment, unauthorized library access, invalid uploads, voided payment totals, and invalid partial payment amounts.
- Use isolated test data and reset/rollback between tests. Do not point tests at production.
- A feature is complete only when its relevant tests pass and its acceptance conditions are met.

## File Organization

- `frontend/` — React app, route views, reusable UI, API client, hooks, validation schemas, and frontend tests.
- `frontend/src/styles/` — shared `tokens.css` and `base.css`; other styles remain in per-component CSS Modules.
- `frontend/src/components/ui/` — shared visual primitives such as buttons, cards, inputs, tabs, dialogs, tags, and seat buttons.
- `backend/` — Spring Boot application, Maven build, feature packages, configuration, and backend tests.
- `backend/src/main/resources/db/migration/` — ordered Flyway migration scripts; never edit an already-applied migration in a shared environment—add a new migration instead.
- `backend/src/main/java/.../<feature>/` — feature-specific controllers, DTOs, services, repositories, entities, and mappers as appropriate.
- `backend/src/test/` — unit and integration tests organized to mirror backend feature packages.
- `ops/` (or a clearly documented equivalent) — deployment and operational configuration that contains no committed secrets.
- `.github/workflows/` — CI checks and scheduled backup workflow. Keep provider credentials in GitHub Actions secrets, not workflow files.
- Keep generated build output, local environment files, database dumps, and uploaded student files out of version control.
