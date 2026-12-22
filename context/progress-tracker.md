# Progress Tracker

Update this file after each meaningful implementation change or accepted project decision.

## Current Phase

- **Project planning and context setup** — product and architecture decisions are being documented; application implementation has not started.

## Current Goal

- Finish a clear, consistent project context set so future coding work can be scoped into small, verifiable feature units.

## Completed

- Defined the product as a study-library management web app for local businesses that rent study seats rather than lend books.
- Defined the first release as a responsive, mobile-first web app for one owner and one library location; students have no sign-in portal in v1.
- Drafted project overview, architecture, UI context, code standards, and AI workflow rules during planning.
- Chose React + TypeScript + Vite, CSS Modules, Spring Boot with Java 21 and Maven, Supabase Auth + PostgreSQL, Tigris private object storage, Netlify frontend hosting, and Render backend hosting.
- Chose REST/JSON over HTTPS, with all business data access routed through Spring Boot.
- Established tenant isolation and a future path for one owner to manage multiple libraries; every library has separate students, seats, plans, payments, and attendance.
- Decided to use Flyway migrations and separate development/production Supabase projects and Tigris buckets.
- Defined database-backed transactions/locking and final database safeguards for seat and locker assignment conflicts.
- Defined important history rules: plans are immutable and archived from future use; enrollments retain plan terms; renewals create a new enrollment period; payment corrections void the original and create a new entry.
- Defined Active and Expired enrollment statuses. Plan expiry marks a student Expired but does not automatically release their seat or locker; the owner confirms release.
- Decided on daily `pg_dump` backups through GitHub Actions to a private Tigris bucket, with about seven daily and four weekly copies and a local Docker restore test.
- Defined the first-release attendance flow as a permanent library QR code plus the student's registered mobile number; rotating QR/PIN verification is deferred and the current flow has a known impersonation limitation.
- Agreed to start with a 30-day trial and subscription direction; device limits are deferred. Subscription billing details remain open.
- Defined a light, modern, professional UI using design tokens, CSS Modules, Radix UI primitives, and Lucide React.

## In Progress

- Review and refine the context documents for consistency before feature implementation planning.

## Next Up

1. Confirm the context files are saved together in the intended project root and update any inconsistent paths or names.
2. Resolve high-impact open decisions listed below, especially subscription behavior, public QR flows, and enrollment/payment rules.
3. Create a build plan that breaks the first release into small units with dependencies and acceptance criteria.
4. Begin implementation only after the first feature unit is specified.

## Open Questions

### Product and Workflow

- Final product name.
- Whether students may have more than one active enrollment period at a library and exact rules for assignments across shifts.
- Exact owner workflow for confirming release of a seat/locker after a student expires.
- Exact due-date calculation, partial-payment allocation, renewal rules, and penalty calculation.
- First-release method for general notices to all students. Personal WhatsApp messages are prepared by the app and sent manually by the owner.
- Duplicate QR registration handling and whether the same mobile number can represent multiple student records within one library.
- Attendance duplicate rules, accepted check-in times, and owner correction audit flow.
- Whether CSV student import is included in v1 or a later release; required format and validation behavior.
- Whether extra seat states such as Reserved or Out of Service are needed; currently deferred.

### Architecture and Operations

- Subscription/payment provider, plan price, billing interval, 30-day trial conversion, grace period, and enforcement details. Current direction after expiry: read-only access and export, no changes.
- Exact student file formats, upload size limits, image compression rules, retention period, and orphan-file cleanup/retry strategy in Tigris.
- Exact free-tier quotas and operational limitations for Netlify, Render, Supabase, Tigris, and GitHub Actions at deployment time.
- Supabase Auth email delivery configuration and production sending limits.
- Exact rate limits, CAPTCHA/anti-spam provider, CORS domains, and monitoring/alerting approach.
- Exact PostgreSQL exclusion constraint or equivalent final safeguard for assignment time-range overlaps.
- Dashboard period boundaries, comparison calculations, and PDF generation method.
- Backup encryption/key handling, restore runbook, and alert destination for failed scheduled backups.
- Future Capacitor release requirements and student-facing push notification implementation remain out of v1.

## Architecture Decisions

- **React + TypeScript + Vite:** one responsive web client can serve desktop, tablet, and mobile, with Capacitor planned for Android later.
- **CSS Modules:** chosen over Tailwind to keep styles in regular CSS and scoped per component.
- **Spring Boot with Java 21 and Maven:** backend owns business rules, API contracts, authorization, and privileged data/storage access.
- **Supabase Auth:** handles owner email/password sign-up, email verification, and password recovery; Spring Boot validates JWTs and enforces library-level access.
- **Supabase PostgreSQL:** relational source of truth; every tenant-owned record is scoped to a library from the start.
- **Tigris:** stores optional private student identity files/photos; database stores object references; access is authorized by Spring Boot using short-lived access.
- **Netlify + Render:** host frontend and backend separately; the browser calls Spring Boot over HTTPS.
- **REST/JSON:** use focused endpoints, including dashboard summary endpoints; GraphQL is not planned for v1.
- **No offline writes in v1:** show a clear failure and do not indicate a change saved unless the backend confirms it.
- **No device limit in v1:** revisit if subscription enforcement requires it.
- **UTC and library time zone:** store precise event instants in UTC; represent local calendar dates and recurring times in library-local terms.
- **Database-backed assignment locking:** protect seats and lockers using a transaction and PostgreSQL lock, check actual intervals, and add a database-level safeguard.
- **Versioned history:** do not silently rewrite plan terms or payments; archive plans and void erroneous payments while retaining history.
- **Separate development and production:** use separate database projects, storage buckets, and credentials.
- **Automated backups:** daily `pg_dump`, private Tigris backup bucket, seven daily/four weekly retention target, and tested Docker restore.

## Session Notes

- Product planning has been conducted one question at a time. Preserve accepted decisions and continue resolving open decisions without re-asking settled questions.
- The design reference for the UI is the user-provided Claude artifact link in `ui-context.md`.
- The first implementation should be owner-focused and online-only. Student portal, student push notifications, multi-branch management, staff accounts/permissions, additional languages, and time-limited/rotating attendance QR codes are later possibilities.
- When requirements are missing or conflicting, ask before implementing the affected behavior. Continue independent work that is not blocked.
- Follow `ai-workflow-rules.md`; use a spec/checklist per feature unit. Add automated tests for business rules as required by `code-standards.md`; run verification commands only when requested.
