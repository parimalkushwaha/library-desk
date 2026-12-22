# Database Schema — First Design Draft

Status: **design draft, not implementation SQL**. UUID primary keys are assumed for application tables. Every tenant-owned record is scoped to a branch/library. PostgreSQL is the source of truth; Flyway will manage migrations.

## Design Principles

- A `business_account` is the billing/ownership group. It owns one or more library branches.
- A `library` is one physical branch/location. Its students, layout, plans, memberships, payments, and attendance are separate from other branches.
- The same person may have separate student records in different libraries.
- Use foreign keys and restrictive deletion behavior for historical records. Soft-delete/archive entities that still have references.
- Store event instants in UTC; store local calendar dates and recurring time-of-day against the library's time zone.
- Money uses `NUMERIC(10,2)` and a consistent currency (initially INR).
- Never calculate an existing student's price by joining to the current price grid. Copy prices into membership lines at enrollment.

## Relationship Overview

```text
Supabase Auth user
  └── business_account_members ── business_accounts
                                  ├── subscriptions
                                  └── libraries (branches)
                                      ├── floors ── halls ── seats
                                      ├── shifts ── hall_shifts
                                      ├── lockers
                                      ├── plans ── plan_prices ── shifts
                                      ├── students ── student_files
                                      │              ├── memberships ── membership_lines
                                      │              │                 ├── seat_assignments ── seats
                                      │              │                 └── locker_assignments ── lockers
                                      │              ├── payments
                                      │              └── refunds
                                      │              └── attendance_records
                                      └── registration_requests
```

## Proposed Tables

### 1. `business_accounts`

One business billing group that may own multiple library branches.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | UUID, primary key | |
| `name` | text, required | Business name, distinct from branch names |
| `created_by_auth_user_id` | UUID, required | Supabase Auth user who opened the account |
| `created_at` | timestamptz, required | |
| `updated_at` | timestamptz, required | |
| `deleted_at` | timestamptz, nullable | Soft-delete account only under a defined retention process |

### 2. `business_account_members`

Links Supabase Auth users to business accounts. V1 creates the owner; staff roles are future work.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | UUID, primary key | |
| `business_account_id` | UUID, FK → `business_accounts.id`, required | |
| `auth_user_id` | UUID, required | Supabase Auth user ID |
| `role` | text/enum, required | V1: `OWNER`; staff roles later |
| `status` | text/enum, required | `ACTIVE` or `REVOKED`; current status only |
| `updated_at` | timestamptz, required | Timestamp of latest status/role change |
| Constraint | unique (`business_account_id`, `auth_user_id`) | Prevent duplicate membership |

### 3. `subscriptions`

One subscription and one 30-day trial per business account. Enforce branch limits in the backend.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | UUID, primary key | |
| `business_account_id` | UUID, FK → `business_accounts.id`, required | Unique active subscription per account in V1 |
| `plan_code` | text, required | Initial proposals: single-branch or up-to-three-branches |
| `status` | text/enum, required | Trialing, active, past due, expired, cancelled (final states to define) |
| `trial_started_at` | timestamptz, required | |
| `trial_ends_at` | timestamptz, required | 30 days after trial start |
| `period_started_at` | timestamptz, nullable | Paid period |
| `period_ends_at` | timestamptz, nullable | Paid period |
| `provider` | text, nullable | Billing provider undecided |
| `provider_subscription_id` | text, nullable | External provider reference |
| `created_at`, `updated_at` | timestamptz, required | |

Initial pricing proposal: **₹199/month for 1 branch**; **₹399/month for up to 3 branches**. Trial applies once per business account. A fourth active branch requires a higher plan. The price/plan for more than three branches remains open. If subscription expires, current direction is read-only access plus export; backend must enforce it.

### 4. `libraries`

One physical branch/location. Use `business_account_id` for billing ownership and tenant grouping.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | UUID, primary key | |
| `business_account_id` | UUID, FK → `business_accounts.id`, required | |
| `name` | text, required | Branch/library display name |
| `address_building` | text, nullable | |
| `address_locality` | text, nullable | Street/locality |
| `city` | text, nullable | |
| `state` | text, nullable | |
| `postal_code` | text, nullable | |
| `contact_phone` | text, nullable | |
| `contact_email` | text, nullable | |
| `time_zone` | text, required, default `Asia/Kolkata` | IANA zone name |
| `created_at`, `updated_at` | timestamptz, required | |
| `deleted_at` | timestamptz, nullable | Archived branch excluded from active branch count |

### 5. `floors`, `halls`, `seats`

Layout hierarchy: **library → floor → hall/zone → seat**.

`floors` columns: `id` UUID PK, `library_id` FK, `name` required, `display_order`, timestamps, nullable `deleted_at`. Default floor labels may be suggested; owner can rename. Active floor name should be unique within a library.

`halls` columns: `id` UUID PK, `library_id` FK, `floor_id`, `name` required, `display_order`, timestamps, nullable `deleted_at`. Active hall name unique within its floor. Enforce (`library_id`, `floor_id`) → `floors` (`library_id`, `id`); add unique (`library_id`, `id`).

`seats` columns: `id` UUID PK, `library_id` FK, `hall_id`, `label` required, timestamps, nullable `deleted_at`. Active seat label unique within a hall. Enforce (`library_id`, `hall_id`) → `halls` (`library_id`, `id`); add unique (`library_id`, `id`). Labels can be reused after a seat is archived; old assignments still reference the old UUID. Permanently delete only seats with no assignment history; otherwise archive. Deleted/archived items are hidden from normal booking choices but retained for history when referenced.

### 6. `shifts` and `hall_shifts`

Shifts are defined once per library and may be offered in multiple halls. Same shift name is not allowed twice in a library; two distinct shifts may have identical times. A shift runs every day in V1.

`shifts` columns: `id` UUID PK, `library_id` FK, `name`, `start_time`, `end_time`, `status` (`ACTIVE`/`ARCHIVED`), `display_order`, timestamps. An end earlier than start means the shift ends the next day; equal start/end is invalid. Active shift name unique per library. Archive shift instead of deleting while used; archived shift with current assignments stays visible as “Closing / No new bookings,” and is hidden from default view after no assignments remain.

`hall_shifts` columns: `id` UUID PK, `hall_id` FK, `shift_id` FK, `created_at`; unique (`hall_id`, `shift_id`). A hall can offer only shifts linked in this table. Shift default price is not stored here; plan pricing is separate.

### 7. `lockers`

Lockers belong to the library, not to a hall. Columns: `id` UUID PK, `library_id` FK, `label`, timestamps, nullable `deleted_at`. Active locker label unique within a library; archived labels may be reused. Delete only if no history; otherwise archive.

### 8. `plans` and `plan_prices`

Plans are library-scoped and immutable after creation except the standard prices in `plan_prices` may be changed for future memberships. Archiving a plan prevents future selection but keeps existing references.

`plans` columns: `id` UUID PK, `library_id` FK, `name`, `duration_months` integer default 0, `duration_days` integer default 0, `default_price` numeric(10,2), `created_at`, `updated_at`, nullable `deleted_at`. At least one duration value > 0. Plan name unique within library. Calendar month arithmetic: Jan 31 + one month resolves to last day of February; membership end date is inclusive (e.g. Dec 20 through Jan 20), then expires the following day.

`plan_prices` columns: `id` UUID PK, `plan_id` FK, `shift_id` FK, `amount` numeric(10,2), `updated_at`; unique (`plan_id`, `shift_id`). Create a row for each plan/shift combination. At plan creation, seed current shifts with the plan's default price. When a new shift is added, create a default-priced row in every active plan; owner may edit per-plan/per-shift prices. Enrollment is allowed only for shifts with a plan price. A plan may be created before shifts exist but cannot be used until price rows exist.

### 9. `students` and `student_files`

One student record belongs to one library. Same person can have a different student record at another library.

`students` columns: `id` UUID PK, `library_id` FK, `first_name` required, `middle_name` nullable, `last_name` required, normalized international `mobile_number` required, `email` nullable, nullable address fields (`address_building`, `address_locality`, `city`, `state`, `postal_code`), `id_type` nullable (`AADHAAR`, `PAN`, `OTHER`), `id_type_other` nullable, `id_number` nullable, `created_at`, `updated_at`. Unique (`library_id`, normalized mobile number). Enrollment status is not stored here; it belongs to each membership.

`student_files` columns: `id` UUID PK, `student_id` FK, `library_id` FK, `file_category` (ID document/photo), `object_key`, `original_filename` (safe metadata), `content_type`, `size_bytes`, `uploaded_at`, `uploaded_by_auth_user_id`. Files are optional, private in Tigris, and accessed only through backend-authorized short-lived access. Deleting/replacing a file removes its old object. Backend validates type/size and compresses photos where suitable.

`storage_deletion_jobs` columns: `id` UUID PK, `provider`/bucket, `object_key`, `requested_at`, `attempt_count`, `last_error` (redacted/safe), `next_attempt_at`, nullable `completed_at`. Do not require a live FK to the student/file row, because cleanup must survive deletion of that row. In one PostgreSQL transaction, enqueue the object key and delete the file metadata/student record; a worker retries Tigris deletion until success (deleting an already-missing object counts as success). Periodically scan for orphaned objects as a safety net. Never log signed URLs or credentials.

### 10. `memberships` and `membership_lines`

`memberships` is the enrollment-period table. A student can have multiple sequential memberships but not overlapping membership periods in the same library. Renewal or plan change creates a new membership; old dates, terms, and payments stay historical.

`memberships` columns: `id` UUID PK, `library_id` FK, `student_id`, `plan_id`, `plan_name_snapshot`, `duration_months_snapshot`, `duration_days_snapshot`, `start_date`, `end_date` (both inclusive local calendar dates), `subtotal`, `discount_total`, `penalty_amount` default 0, nullable `penalty_reason`, `amount_due` (recomputed total after discounts plus combined penalty), nullable `due_date` (required if unpaid balance > 0), nullable `cancelled_at` timestamptz, nullable `cancelled_by_auth_user_id`, nullable `cancellation_reason`, `cancelled_unpaid_balance_waived` numeric(10,2) default 0, `created_at`, `updated_at`. Add unique (`library_id`, `id`) and enforce (`library_id`, `student_id`) → `students` (`library_id`, `id`), with an equivalent same-library composite FK for the plan reference. Derive `UPCOMING`, `ACTIVE`, or `EXPIRED` from the current date in the library's time zone; do not store these date-dependent states. Cancellation is a separate final state/event marked by `cancelled_at`; do not reuse `EXPIRED` for cancellation. Cancellation takes effect immediately when confirmed, including during a shift, and releases all of the student's seats and lockers across every shift. Store who cancelled it and the optional reason. On cancellation, close the membership with no remaining amount to collect; record any unpaid balance waived at cancellation in `cancelled_unpaid_balance_waived`. Expiration alone does not release seats/lockers; owner confirms release. Membership must have at least one selected shift. It can be saved without seat assignments and is shown as “Needs seat.”

`membership_lines` columns: `id` UUID PK, `library_id` FK, `membership_id`, `shift_id`, `shift_name_snapshot`, `shift_start_time_snapshot`, `shift_end_time_snapshot`, `line_start_date`, `line_end_date`, `plan_price_id` nullable FK/reference, `list_price` snapshot, `discount_type` (fixed or percentage), `discount_value`, `discount_amount`, `discount_reason` nullable, `amount` final line price, `status` (`ACTIVE`/`VOIDED` if correction behavior is adopted). Add unique (`library_id`, `id`) and same-library composite FKs to `memberships`, `shifts`, and plan-price rows as applicable. At most one active line for a given (`membership_id`, `shift_id`) at a time; line effective dates must be within its membership dates. One or more shifts are selected from the plan; owner applies an optional per-shift custom discount/price adjustment before saving. Prices/discounts and shift name/hours snapshots lock after save. During an active membership, the owner may append a new line to add a shift; set that line's start date to when the shift begins and end date to the existing membership end date. Do not change the membership's original start/end dates or existing lines. Recompute membership totals from active lines and penalty when adding a line; retain payment rows and update the remaining balance. Analytics count this as an added charge and occupancy from the line/assignment start date, not as a new membership or payment. Never read current `plan_prices` or current shift hours to determine an existing student's price or schedule. Editing a saved shift affects future memberships; existing memberships use their snapshots for history, receipts, and assignment overlap checks.

### 11. `seat_assignments` and `locker_assignments`

Assignments are separate from memberships and membership prices, so seat/locker changes never rewrite fees or enrollment history. One assignment row represents one membership line (one shift) for one resource and date range. Same seat may be assigned to one student across multiple shifts; create one row per shift. A student cannot have two seats in the same shift. Initial assignment is all-or-none for all selected membership lines, saved atomically; later the owner may change one shift's seat independently.

`seat_assignments` columns: `id` UUID PK, `library_id` FK, `membership_line_id`, `seat_id`, `start_date`, nullable `end_date`, nullable `released_at` timestamptz, timestamps. Enforce (`library_id`, `membership_line_id`) and (`library_id`, `seat_id`) composite FKs so both belong to the same library. Assignment dates must fall within the linked membership line's dates, except an expired assignment may remain held until owner release or renewal. `released_at` records an early release at an exact instant in UTC; it is needed because cancellation must release seats immediately, including mid-shift. Reassignment ends old assignment the day before new assignment starts; new start must be today or future and within the new line dates. Assignment may remain held after the prior membership expires until owner confirms release or processes a renewal. On renewal, the new membership and its assignment period start on the chosen new start/seat-assignment date; close the old assignment on the preceding date, even if that date is after the prior membership end. If the student does not renew, the old assignment stays held until owner release. Prevent overlapping use by different students, including overlaps across differently named shifts and overnight ranges. Initial seat selection shows seats available for all selected shifts; if none work across all, owner can select different seats per shift.

`locker_assignments` columns: `id` UUID PK, `library_id` FK, `membership_line_id`, `locker_id`, `start_date`, nullable `end_date`, nullable `released_at` timestamptz, timestamps. Enforce (`library_id`, `membership_line_id`) and (`library_id`, `locker_id`) composite FKs so both belong to the same library. Optional per selected shift. The same student may reuse the same locker across their shifts; prevent overlapping locker use by different students. Follow seat assignment change/release and renewal transition rules; cancellation sets `released_at` immediately for every locker assignment under the membership.

### 12. `payments`

Payment rows link to a membership, not directly to a plan or price row. Payments apply to the total membership balance. Balance = membership `amount_due` minus confirmed payments. Do not allow payment above remaining balance in V1.

Columns: `id` UUID PK, `library_id` FK, `membership_id` FK, `amount` numeric(10,2), `method` enum/text (`CASH`, `UPI`, `BANK_TRANSFER`, `CARD`, `OTHER`), nullable `reference_or_note`, `paid_at` timestamptz, `status` (`CONFIRMED`, `VOIDED`), nullable `void_reason`, nullable `voided_at`, `created_by_auth_user_id`, `created_at`. Void reason required when voiding. Never edit/delete a payment to correct it: mark original voided and add a new payment. Totals/reports exclude voided payments but show them in history. Due date required while any balance is unpaid; no due date needed for paid-in-full memberships.

### 13. `refunds`

Refunds are separate financial records linked to the cancelled membership, not to a particular payment. This works when the student paid in multiple installments. A membership may be cancelled with no refund, or with one or more refunds entered manually by the owner. Refund method and payment reference are not required in v1.

Suggested columns: `id` UUID PK, `library_id` FK, `membership_id` FK, `amount` numeric(10,2), nullable `reason`, `refunded_at` timestamptz, `created_by_auth_user_id`, `created_at`. Enforce same-library membership FK. The sum of refunds for a membership must never exceed its total confirmed payments; enforce this in a locked database transaction because it is an aggregate across rows. A refund does not modify or void the original payment, does not reopen a cancelled membership, and is reported separately from payment totals. Cancellation is final; if the student returns, create a new membership.

### 14. `attendance_records` and correction audit

Attendance check-in record stores the student and time only (plus keys/audit metadata); no shift selection or attendance shift field. One record per student, library, and local calendar date. Permanent library QR plus normalized registered mobile number in V1. Student must have a seat assignment in effect to check in; expired students may still check in until owner releases the assignment. Allow check-in from 15 minutes before to 15 minutes after the shift starts. Owner can review/correct; preserve previous/new values in an audit record.

Possible columns: `id` UUID PK, `library_id` FK, `student_id`, `membership_id`, `attendance_local_date`, `checked_in_at` timestamptz, `source` (`QR`/`OWNER`), `created_at`, `updated_at`. Enforce same-library composite FKs from attendance to student and membership. Unique (`library_id`, `student_id`, `attendance_local_date`). Link attendance to the membership whose still-held seat assignment authorizes check-in. Derive a dashboard flag `checked_in_after_expiry` by comparing the check-in's library-local date with that membership's `end_date`; do not store a duplicate boolean unless reporting performance later requires it. Correction audit stores record ID, old/new check-in instants, reason, owner auth ID, and changed timestamp.

### 15. `registration_requests`

Public QR submissions remain separate from confirmed student records. Fixed core fields; owner can enable/disable optional form fields (middle name, email, address, ID details/uploads). Owner actions: continue to enrollment, save as Prospective Student, reject. Reject requests can be re-submitted immediately; one open request per library/mobile; repeated open submissions do not create duplicates or repeated notifications. Retain rejected PII/uploads for 30 days then delete them. On conversion, copy needed details and clear personal fields from the request. Exact Converted status/link is deferred.

Possible columns: `id` UUID PK, `library_id` FK, request fields matching the form, normalized mobile, `status` (`PENDING`, `PROSPECTIVE`, `REJECTED`, possible conversion status deferred), `submitted_at`, `reviewed_at`, optional owner note, optional `student_id`/prospect reference if later approved, nullable `personal_data_deleted_at`. Uploads should reference `student_files` or a request-file table; exact design pending.

### 16. `prospective_students` and follow-ups (partially open)

Owner can add a prospective student manually or save a QR request for follow-up. It is separate from enrolled students. Names/contact details and notes/reminders are needed. The exact conversion status/linkage and duplicate rules are intentionally undecided. Implement only after those rules are confirmed.

### 17. Registration form settings

Potential one-row-per-library table to store which optional QR fields are enabled, plus timestamps. Core fields remain fixed. Exact representation (individual boolean columns vs JSON settings) remains open; prefer explicit boolean columns while the field list is small.

## Critical Constraints and Transaction Rules

- All mutable entities are scoped to a library; backend verifies that the authenticated business account has access to that library.
- The database must enforce tenant consistency using composite foreign keys, not only backend checks or separate single-column foreign keys. Example: (`library_id`, `student_id`) → `students` (`library_id`, `id`).
- Layout children such as halls and seats carry `library_id` and use composite foreign keys to their parent, preventing cross-library floor/hall/seat references. Every referenced table needs a matching unique key on (`library_id`, `id`).
- A student mobile number is normalized and unique within a library.
- Active plan name unique within its library; active shift name unique within a library; active hall name unique within floor; active seat label unique within hall; active locker label unique within library.
- Each `plan_prices` pair (`plan_id`, `shift_id`) is unique. A membership may have historical lines for the same shift, but at most one currently effective line for a (`membership_id`, `shift_id`) pair; implement with an appropriate partial unique constraint or equivalent transaction validation.
- A student cannot have overlapping memberships in the same library.
- Seat/locker assignments are checked by actual clock intervals, including overnight ranges and different shift names; shifts with same times still conflict if they would allocate one resource to different students at the same time. The same student may reuse the same seat/locker across overlapping shifts.
- For seat/locker availability across different students, use a database transaction that locks the resource row, then checks assignment date ranges together with the membership-line shift-time snapshots. Do not rely on an in-memory lock. A PostgreSQL exclusion constraint may be added only if it correctly expresses the different-student exception; this needs validation during migration design.
- A membership line may have multiple sequential assignment-history rows, but their effective date ranges must not overlap; it may have at most one seat assignment on any date. Enforce this with a database range constraint where practical, with transactional validation as a safeguard.
- Membership cancellation is final and takes effect immediately. Store the UTC cancellation instant, the owner who confirmed it, and an optional reason; release every associated seat and locker immediately, including during a shift. Keep cancellation distinct from date-derived expiration.
- Refunds are optional and entered manually. They are linked to the membership, limited cumulatively to confirmed payments minus earlier refunds, and do not alter or void payment rows. Do not create a new amount due from recording a refund.
- Initial multi-shift seat/locker allocation is atomic: all required seat assignments save or none do. Lock resource rows in deterministic order to reduce deadlocks; check availability inside transaction; use a PostgreSQL-level final safeguard where practical.
- Same student may reuse the same seat/locker across their own overlapping shifts; do not treat that as a conflict.
- Calendar date intervals for memberships/assignments are inclusive in UI. For database overlap constraints, normalize to half-open intervals internally (`[start_date, end_date + 1 day)`) to make back-to-back assignments unambiguous.
- Deleting a referenced floor/hall/seat/locker/shift/plan must be blocked or converted to archive/soft-delete; historical FKs must not be broken.
- Hard-delete a student only if there is no enrollment, payment, attendance, assignment, or other history. Delete their uploaded files with the record.
- Database deletion and Tigris object deletion are not one atomic transaction. Enqueue object-deletion jobs in the same database transaction as metadata/student deletion; retry asynchronously and periodically scan for orphans.

## Open Decisions Before SQL Migrations

- Billing provider and subscription state transitions; exact price/plan for 4+ branches.
- Whether an owner can have multiple business accounts or only one account with many branches.
- Exact membership line total/overall total formula naming and precision/rounding rules.
- Whether an owner may create multiple business accounts, or only one account with many branches.
- Exact student/QR upload references, request upload cleanup, and rejected request PII deletion job.
- Exact assignment locking/overlap constraint implementation for recurring shift windows and dates.
- Whether an attendance check-in timestamp needs any further context for owner corrections/audit.
- Full schema for prospective students, follow-up reminders, and conversion is deferred.
- Exact registration form setting columns and how optional uploads move from requests to student records.
- Trial/subscription downgrade and reactivation edge cases beyond blocking creation of branches over plan limit.

## Next Design Step

Review the proposed table list and resolve open decisions that affect keys, constraints, or totals. Then produce versioned Flyway SQL migrations from this design; do not generate migrations directly from this draft before review.
