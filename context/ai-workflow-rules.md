# AI Workflow Rules

## Approach

- Work incrementally, one clearly defined feature unit at a time.
- Use the project context files as the source of truth for product scope, architecture, UI, and code conventions.
- Implement against an agreed feature spec or checklist. Do not invent product behavior from assumptions.
- Before editing, inspect the relevant files, existing patterns, and applicable project instructions. Briefly state the intended change when work is more than a trivial edit.
- Keep changes focused and reviewable. Prefer the smallest complete change that meets the agreed acceptance criteria.
- Preserve existing user work. Do not discard unrelated edits or overwrite files without understanding their purpose.

## Scoping Rules

- Build one feature or one cohesive maintenance task at a time.
- Prefer small increments with a visible or verifiable outcome over broad speculative changes.
- Keep changes within a single system boundary when practical. Do not combine unrelated frontend, backend, database, and operations work into one unit without a clear dependency.
- Avoid adding packages, infrastructure, or abstractions before a feature needs them.
- Do not expand a unit beyond its spec. If adjacent work is necessary, explain why and update the scope before proceeding.

## When to Split Work

Split an implementation unit when it combines:

- Independent frontend and backend outcomes that can be built and reviewed separately.
- Multiple unrelated API routes or user workflows.
- Feature work with deployment, backup, or infrastructure changes that are not required for that feature.
- Behavior that is not defined in the context files or accepted spec.
- Changes too broad to verify against a concise acceptance checklist.

Keep work together when the pieces are tightly coupled and neither part has a meaningful, verifiable result by itself. State the dependency in the spec.

## Handling Missing or Conflicting Requirements

- Do not invent product behavior that is absent from the context files or current feature spec.
- If a requirement is ambiguous, conflicts with another decision, or affects privacy, financial records, access control, or data integrity, ask the owner before implementing that behavior.
- Continue independent work that is not blocked by the open question.
- When a decision is made, update the relevant context document or feature spec so future work uses the same rule.
- Track unresolved decisions in the relevant open-decisions section or progress tracker; do not silently resolve them in code.

## Security and Data Handling

- Never place secrets, credentials, private keys, access tokens, real student data, payment data, or private uploaded files in source control, logs, examples, screenshots, or test fixtures.
- Keep privileged database and Tigris credentials on the backend or in deployment secret stores. Never expose them in frontend code or build variables.
- Treat every client-provided identifier as untrusted; follow `architecture.md` authorization and library-isolation rules.
- Do not weaken authentication, authorization, validation, upload privacy, payment history, or database constraints to make a feature appear to work.
- Use synthetic data for development and automated tests.

## Protected Files and Changes

- Do not modify third-party library internals, generated build output, generated code, or dependency files except when the feature explicitly requires a documented dependency change.
- Do not edit production data or run destructive database operations as part of ordinary implementation.
- Do not change deployment secrets, account settings, hosted production resources, or external services unless the task explicitly calls for that action.
- Do not delete or rewrite existing files until their role and current contents have been inspected.
- Do not commit, push, publish, deploy, or send external communications unless the user explicitly asks for that action.

## Tests and Verification

- Add or update automated tests for business behavior and important edge cases as required by `code-standards.md` and the feature spec.
- Do not run tests, builds, linters, or other verification commands unless the user or the current task explicitly asks for verification. When verification is requested, run the commands that match the changed area and report the results accurately.
- Never claim a check passed unless it was actually run and completed successfully.
- If a required check cannot run, state the exact blocker and what remains unverified.
- Do not move to the next feature unit while a required acceptance condition is failing or unverified.

## Keeping Context Documents in Sync

Update the relevant context file when implementation or an accepted decision changes:

- Product scope, user roles, workflows, or success criteria → `project_overview.md`.
- Stack, system boundaries, storage, authentication, authorization, time handling, or invariants → `architecture.md`.
- Visual tokens, responsive patterns, component behavior, or accessibility guidance → `ui-context.md`.
- Coding, testing, file organization, or API conventions → `code-standards.md`.
- Agent workflow or review rules → `ai-workflow-rules.md`.
- Current implementation state, completed units, and unresolved decisions → `progress-tracker.md` when that file exists.

Keep documentation changes concise and consistent with the implemented behavior. Do not change a product rule in code without recording the accepted decision in the relevant context/spec.

## Before Closing a Feature Unit

1. Confirm the implementation matches the feature spec and acceptance checklist.
2. Confirm the applicable architecture invariants and access-control boundaries are preserved.
3. Add or update tests required by the spec and code standards.
4. Run verification only when requested; report exactly what was run and its outcome.
5. Update the relevant context documents and progress tracker if they exist.
6. Summarize what changed, what was verified, and any remaining risks or open decisions.

## Progress Tracking

- Mark a unit as in progress when implementation begins and complete only after its acceptance criteria are satisfied.
- Record blockers and open questions without marking dependent work complete.
- Keep progress updates factual and brief; do not imply deployment, publication, or external changes unless they occurred.
