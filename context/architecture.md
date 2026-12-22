# Architecture Context — Study Library Management Platform

## Architecture Goals

- Use free-tier services for the initial build where practical, while keeping services and code replaceable so the product can scale later.
- Keep business rules and privileged data access in the Spring Boot backend.
- Keep data belonging to different library businesses isolated from the start.
- Make the responsive web app usable on phones, tablets, and computers; package the same web app for Android with Capacitor later.
- Prefer clear, maintainable patterns over extra infrastructure that the first release does not need.

## Stack

| Layer                      | Technology         					  |                     Responsibility |

| Frontend framework         | React + TypeScript          				  | Responsive owner-facing web application |
| Frontend tooling           | Vite                        				  | Local development and production build |
| Styling                    | CSS Modules, external libraries such as bootstrap ,antd etc| Component-scoped responsive styling; no Tailwind |
| Android packaging (later)  | Capacitor                   				  | Package the web app for Android / Play Store distribution |
| Backend framework          | Spring Boot with Java 21 LTS 				  | REST APIs, business rules, authentication-token checks, validation, and privileged access to data and files |
| Build tool                 | Maven                      				  | Backend dependency and build management |
| API style                  | REST + JSON over HTTPS      				  | Communication from React/Capacitor clients to Spring Boot |
| Authentication             |  Supabase Auth              				  | Owner sign-up, email/password sign-in, and email verification/password recovery |
| Authorization              | Spring Security / backend checks | Verify Supabase Auth JWTs and verify the authenticated owner has access to each requested library |
| Relational database        | PostgreSQL on Supabase       				  | Library configuration and operational records |
| ORM/data access            | Spring Data JPA + Hibernate      			  | Standard persistence operations; explicit PostgreSQL queries where needed |
| Schema migration           | Flyway                         				  | Version and apply database schema changes consistently |
| Object storage             | Tigris                     			          | Private storage for optional identity documents and student photos |
| Frontend hosting           | Netlify                      				  | Serve the built React web application |
| Backend hosting            | Render                      				  | Run the Spring Boot API service |
| Push delivery (later)      | Firebase Cloud Messaging or equivalent, to be re-evaluated | Push notices after a student-facing app or web experience exists |
| Automated database backups | GitHub Actions + `pg_dump` + private Tigris bucket         | Scheduled PostgreSQL backups and retention |



Use vendor-neutral configuration and small provider adapters where practical, especially for object storage and notifications. Do not build the frontend around Supabase Data APIs; frontend data requests go through Spring Boot.

## Deployment and Environments

### Request Path

```text
React web app on Netlify
        │ HTTPS REST/JSON requests with Supabase Auth access token
        ▼
Spring Boot API on Render
        ├── PostgreSQL connection ──► Supabase PostgreSQL
        └── private object operations ──► Tigris
```

The browser must never receive database credentials, Tigris credentials, Supabase service-role credentials, or other privileged secrets. Keep secrets in the relevant hosting/workflow secret stores and out of source control and frontend build variables.

### Environment Isolation

- Maintain separate development and production environments.
- Use separate Supabase projects/databases and separate Tigris buckets for development and production.
- Keep environment-specific credentials and URLs separate.
- Apply Flyway migrations to the intended environment as part of controlled deployment.
- Do not use production student or payment data for local development.

### Hosting Constraints

- The initial target uses free tiers where available. Document free-tier limitations that affect uptime, paused services, quotas, backups, and data retention before production use.
- Keep the application portable enough to move to paid plans or other providers without changing core domain logic.
- Render, Netlify, Supabase, Tigris, and GitHub plan limits/prices can change; verify current limits when deploying.

## System Boundaries

Suggested repository boundaries:

- `frontend/` — React application, UI state, forms, client-side validation for usability, API client, and responsive presentation. It must not access PostgreSQL directly or contain privileged service keys.
- `backend/` — Spring Boot application, REST controllers, authentication and authorization enforcement, domain/business rules, database transactions, storage access, and server-side validation.
- `backend` feature packages (for example `students`, `seats`, `plans`, `payments`, `attendance`, `reports`) — keep each feature's API, application/business logic, and persistence concerns together where practical.
- `database migrations` — Flyway versioned migration files, stored with the backend and reviewed like application code.
- `ops/` or equivalent deployment configuration — environment setup and operational documentation; do not commit secrets.
- GitHub Actions workflow — scheduled backup job and backup retention. It must use narrowly scoped secrets and report failures.

Exact folder and package names can follow the generated project structure, but these ownership boundaries should remain clear.

## Storage Model

### PostgreSQL (Supabase)

Store structured operational data, including:

- Owner-to-library ownership and access relationships.
- Library settings, including the library time zone.
- Floors, zones/halls, seats, lockers, shifts, and their active/archived states.
- Student identity/contact fields and enrollment status.
- Prospective student requests, notes, and follow-up reminders.
- Immutable plan definitions and plan terms snapshotted onto each enrollment.
- Enrollment periods, seat/shift/locker assignments, due amounts, payments, and payment corrections.
- Attendance events and correction history.
- Data needed to produce reports and dashboard summaries.

Each tenant-owned record must be scoped to a `library_id` (directly or through a verifiable parent relationship). Queries and mutations must authorize the owner against that library. Never rely on a client-supplied `library_id` without validating ownership in the backend.

An owner may manage multiple libraries later. Each library has its own students, seats, plans, payments, and attendance records. A student can have distinct records/enrollments at different libraries; data must not be merged across libraries merely because mobile numbers match.

### Tigris Object Storage

- Store optional student ID documents and photos/selfies in private Tigris buckets.
- Keep an object key, file metadata, and owning library/student reference in PostgreSQL; do not store permanent public URLs as authorization.
- Spring Boot authorizes file access and returns short-lived signed links or streams the file after authorization.
- Validate allowed file types and size on the backend. Resize/compress photos when appropriate; preserve document readability and do not blindly recompress PDFs.
- When an owner deletes or replaces a file, delete the old object from Tigris as well as updating the database reference. Handle partial failure safely (for example, retry cleanup) so orphaned files can be found and removed.
- Keep development and production buckets separate.
- Exact permitted formats, size limits, image-processing rules, retention rules, and cleanup retry mechanism remain open decisions.

## Authentication and Access Model

### Owner Authentication

- Owners self-register in the first release; signup is not invite-only.
- Use Supabase Auth with email and password. Require email verification. Owner mobile number is contact data, not the authentication identifier.
- Password reset/recovery uses the Supabase Auth email flow, not SMS OTP.
- React obtains and refreshes the Supabase Auth session and sends its access JWT as a bearer token to Spring Boot.
- Spring Boot validates JWT signature, issuer, audience, expiry, and required claims using Supabase's supported signing-key/JWKS approach. Do not trust user IDs or roles supplied in request bodies.
- Link the Supabase Auth user ID to one or more owner/library access records. Every protected operation must check both authentication and authorization for the target library.
- The backend is authoritative for authorization even though Supabase Auth handles authentication.

### Public and Protected API Access

- Only QR registration submission and QR attendance check-in endpoints are intentionally public in the first release.
- All owner operations—student management, seats, shifts, lockers, plans, payments, attendance administration/reports, imports, and private file access—require a valid owner JWT and library authorization.
- Public endpoints require server-side validation, rate limiting, anti-spam protection, and safe error responses.
- CORS must allow only configured frontend origins for each environment; do not use a wildcard origin with credentials.

### QR Attendance Limitation (Known First-Release Trade-off)

- Use a permanent library attendance QR code in the first release.
- After scanning it, a student enters their registered mobile number; the backend matches it to a student in that library and records attendance.
- Do not require student login, SMS verification, PIN, or rotating/TTL QR codes in the first release.
- A permanent QR plus a known mobile number does not prove the student is physically present or is the person named. Record this as a known limitation. Consider a short-lived rotating QR, PIN, or another verification method in a later version.
- Prevent duplicate or abusive submissions through validation, rate limits, and a clear attendance policy; exact duplicate-check rules remain open.

### Account and Subscription States

- Do not enforce a simultaneous device limit in the first release.
- The product intends a 30-day trial and paid subscription, but subscription provider, billing flow, entitlement enforcement, and trial-expiry behavior need final decisions.
- Current product direction: after a subscription expires, allow read-only access and export while blocking changes. Implement this consistently in backend authorization, not only by hiding frontend controls.

## Time and Date Handling

- Configure one IANA time-zone identifier per library (for example, `Asia/Kolkata`).
- Store instants—events that happened at a precise moment, such as payment creation or attendance check-in—as UTC timestamps.
- Store calendar dates and recurring times-of-day in local terms where appropriate (for example, a due date or a recurring shift's local start time).
- Convert instants for display using the library time zone. Do not infer time-zone behavior from shift names.
- Use explicit start-inclusive/end-exclusive interval semantics for assignments, so a seat assigned 09:00–13:00 can be assigned again beginning at 13:00 without overlap.
- Exact treatment of all-day plans, daylight-saving changes for future non-India libraries, and date-only due-date cutoff times remains to be defined.

## Assignment Integrity and Concurrency

### Seat and Locker Assignment

- Seat and locker availability is based on actual date/time intervals, not the shift label. Shift names such as “Morning” or “Full Day” are owner-defined labels; backend logic must use the configured times.
- Prevent two active assignments from occupying the same seat during overlapping intervals.
- Prevent two active assignments from occupying the same locker during overlapping intervals.
- A student may have assignments across different shifts, but cannot have more than one seat in the same shift.
- When plan end time passes, the student becomes `EXPIRED`; the existing seat and locker assignments remain until the owner confirms their release.
- If a shift is archived while students remain assigned, show it as `CLOSING` / `NO_NEW_BOOKINGS`, keep existing students visible, and block new assignments. Hide archived shifts from the default view after no assignments remain.

### Transaction and Database Safeguards

For assignment changes, the service must perform a single database transaction:

1. Lock the relevant seat or locker row using a PostgreSQL-backed lock (for example, JPA pessimistic write lock / `SELECT ... FOR UPDATE`).
2. Check actual time-interval conflicts and student-per-shift rules after obtaining the lock.
3. Save the assignment only if all rules pass.
4. Commit; the database releases the lock.

Locks must be database-backed, not Java in-memory locks, so they coordinate across backend instances and restarts. Add a database-level final safeguard where practical (such as a PostgreSQL exclusion constraint for non-overlapping ranges), or document the equivalent enforcement if a constraint cannot express the rule. Return a clear conflict response (HTTP 409) when another request has taken the resource.

## Immutable and Auditable Records

- Store plan definitions as immutable: an owner cannot edit a plan. A plan is unique within its library by fee plus duration; attempting to create a duplicate returns a clear “plan already exists” result.
- Removing a plan archives it from future selection; do not physically delete it while enrollments or historical records refer to it.
- Each enrollment stores a snapshot/reference of the plan's terms, price, and duration. Later changes to other plans or plan catalog records must not alter an existing enrollment.
- Renewal creates a new enrollment period under the same student record; preserve earlier enrollment periods and payment history.
- Payment entries are append-only for correction purposes. A correction marks the original payment `VOIDED` and creates a new payment entry. Totals and reports exclude voided entries but retain them in the audit history.
- Attendance corrections should retain who changed the record, when, and the previous/new values.
- Use explicit status transitions and timestamps for lifecycle changes; avoid silently deleting records that have financial or attendance history.

## API and Dashboard Design

- Use versionable REST endpoints with JSON payloads over HTTPS, rooted under a stable prefix such as `/api/v1` (exact naming can be finalized during implementation).
- Keep request/response DTOs separate from JPA entities; never serialize entities directly as the public API contract.
- Validate inputs on the backend even when the frontend also validates for usability.
- Use consistent error responses with a stable code, human-readable message, and field details when applicable. Do not leak SQL, stack traces, or secret values.
- Use a focused dashboard summary endpoint that returns the required figures for a requested period. Graphs should be based on backend-defined, consistent calculations.
- Dashboard domains: seat occupancy, fees, attendance, and prospective students/follow-ups. Period comparisons include last week, month, three months, and year; exact date boundaries and comparison calculations remain open.
- PDF report generation must be authorized, scoped to one library, and bounded to prevent unbounded export requests.
- Paginate potentially large student, payment, and attendance lists; enforce safe maximum page sizes.

## Backups and Recovery

- Run a daily PostgreSQL `pg_dump` through a GitHub Actions workflow.
- Upload dumps to a separate private Tigris backup bucket (distinct from student-upload storage).
- Retain approximately seven daily and four weekly copies; delete older copies according to a documented retention script.
- Protect backup objects with encryption in transit and at rest, restrict access to the workflow identity/credentials, and never expose them publicly.
- Store database and Tigris credentials as GitHub Actions secrets with least privilege. Do not print credentials or dump contents in logs.
- Ensure scheduled runs visibly report failure; missing or failed backups must not pass silently.
- Test restore into a local PostgreSQL database in Docker before relying on backups. Re-test after meaningful schema/backup changes.
- Document a recovery procedure including how to restore the database and corresponding object references/files. Database backups do not automatically include Tigris student uploads.
- Free-tier limits, database pause behavior, backup availability, and storage quotas must be checked against current provider plans before production use.

## Invariants

1. The React client never connects directly to PostgreSQL and never receives privileged Supabase or Tigris secrets.
2. Every tenant-owned record and private file is authorized against the current owner and library on the backend; client-supplied IDs are never trusted without checking ownership.
3. Seat and locker assignments cannot overlap in actual time; checks occur inside a database transaction with PostgreSQL-backed locking and a database safeguard.
4. A student cannot have more than one seat in the same shift; the backend and database must enforce this rule.
5. Passing a plan end date changes enrollment status to `EXPIRED`, but does not release assigned seats or lockers until owner confirmation.
6. Expired fees do not automatically cancel enrollment, alter seat assignments, or block attendance.
7. Existing enrollment terms do not change when plan catalog data changes; plans are immutable and enrollments retain their original terms.
8. Voided payments remain auditable and are excluded from balances and reports; corrections create new payment records.
9. Library time zone is explicit. Store precise event instants in UTC and represent local dates/times as local values with the library zone applied at conversion boundaries.
10. Public QR endpoints are limited to the intended registration and attendance flows and are protected with validation, rate limits, and anti-spam controls.
11. Sensitive files remain private, use short-lived access, and are deleted from object storage when the owner removes or replaces them.
12. Production and development databases, storage buckets, and credentials are separate.
13. Database schema changes are versioned and applied through Flyway; do not rely on automatic ORM schema creation/update in production.
14. Subscription expiry and read-only restrictions are enforced by the backend, not only by the UI.

## Open Architecture Decisions

- Exact Spring Boot version and dependency versions compatible with Java 21 and Render.
- Exact free-tier limits and upgrade triggers for Render, Netlify, Supabase, Tigris, and GitHub Actions at deployment time.
- Supabase Auth JWT validation library/configuration and token/session revocation behavior.
- Whether email sending for verification/password recovery uses Supabase's default email service or a configured provider; verify production sending limits.
- Subscription billing provider, trial conversion, grace period, and exact read-only/export enforcement.
- Whether a student record is unique per library by mobile number, and how duplicate registrations are resolved.
- Exact upload formats, limits, image processing, virus/malware scanning approach, and private object cleanup retries.
- Exact QR registration abuse controls and whether prospective-student uploads are accepted before owner approval.
- Attendance duplicate behavior, acceptable check-in windows, and manual attendance process.
- Whether backdated/future seat and locker assignments are allowed, and how cancellations/reassignments are recorded.
- Exact database-level non-overlap enforcement strategy for time ranges and shift-specific student constraints.
- Dashboard period boundaries, report timezone behavior, PDF generation method, and export limits.
- CORS origins, production domain names, rate-limit thresholds, CAPTCHA/anti-spam provider, and secrets rotation process.
- Object storage bucket naming and permissions; separate student-file and backup buckets in each environment.
- Monitoring/alerting for API failures, migration failures, backup failures, and storage/database quota thresholds using free-tier-compatible options.
- Future Capacitor packaging requirements, web push support, native push tokens, and student-facing access are out of first-release scope.
