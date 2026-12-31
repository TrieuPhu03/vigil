# Vigil | Implementation backlog

**Current state** — Planning only. All implementation steps below are open. Start with SOP-001.1 once coding is authorized. No GitHub issue, PR, CI result or deployment is implied by a task ID.

## Working agreement

Each numbered section is a parent task. Work on one numbered step at a time by default. A parent ID selects its first eligible unchecked step. Use the step ID in the issue body, PR description and evidence. Follow [Hybrid AI Workflow](AI_WORKFLOW.md), [dev and main workflow](GIT_CICD.md) and the [test matrix](TESTING.md). Requirements R1–R8 are in the [PRD](PRD.md). Milestones are in the [roadmap](ROADMAP.md).

Only check a step when its outcome has been verified. Add a row to the evidence log with the results. Keep a blocked remote action open while completing independent local work. For implementation changes inspect the diff, update affected documentation and include a regression test when appropriate. Close the linked issue after the PR merges.

## SOP-001 · Foundation

R1, R8 · T1, T8 · No prerequisites. Keep D1, authentication, Cron and full dashboard features out of this task.

- [ ] SOP-001.1 — Create the minimal pnpm workspace, typed health route, generated specification and Next.js client. Reserve the demo package. Verify the live local response, failure and retry, build, lint, strict types and route test. Document local startup.
- [ ] SOP-001.2 — After 001.1, prepare PR CI for both dev and main, ignore rules, PR template and dependency checks. Use a read-only job with no production secrets. Validate the workflow and run applicable checks locally.
- [ ] SOP-001.3 — After 001.2 and authorized GitHub setup, review repository history and activate required PR checks for dev and main. Verify work branches target dev and only dev can target main. Show a failing check followed by a passing correction. Verify that a merge triggers no production release.

## SOP-002 · Storage and private target

R2 · T2 · Depends on SOP-001.1. Extend CI as tests become available.

- [ ] SOP-002.1 — Model monitors, checks, incidents and audit records with Drizzle. Generate and review the first migration. Verify clean local install, uniqueness constraints and idempotent rerun.
- [ ] SOP-002.2 — Configure the private demo Worker and local service binding. Confirm 200 and simulated 503, no arbitrary target input and disabled public routes. Document the two-Worker startup command.

## SOP-003 · Scheduled observation and incident state

R2, R3 · T2, T3 · Depends on SOP-002.1 and SOP-002.2.

- [ ] SOP-003.1 — Test slot normalization, pause and outcome classification first. Implement due selection and probing. Demonstrate 200, 503 and checker error without a live external target.
- [ ] SOP-003.2 — After 003.1, wire the scheduled handler and atomic check plus transition batch. Prove the full T3 sequence, racing duplicates and forced failure on local D1. Verify notifications, if enabled, only follow committed transitions.
- [ ] SOP-003.3 — After 003.2, implement bounded cleanup and sanitized error reporting. Test the 30-day boundary and preservation of incident summaries. Confirm cleanup or probe failure does not silently mark a service healthy.

## SOP-004 · Public status

R4 · T4 · Depends on SOP-003.2.

- [ ] SOP-004.1 — Implement the public status contract and generated OpenAPI entry. Verify bounded results, no private fields, null uptime and coverage for incomplete windows.
- [ ] SOP-004.2 — After 004.1, build the public page with real local data. Verify simulated label, UTC times, anonymous access, missing samples, refresh failure and recovery on mobile and desktop.

## SOP-005 · Operator access and controls

R5, R6 · T5, T6 · Depends on SOP-002.1 and SOP-003.2.

- [ ] SOP-005.1 — Generate Better Auth tables with the Drizzle adapter. Verify an upgrade preserves existing data. Mount same-origin auth and check isolated session fixtures. Document local OAuth configuration without credentials.
- [ ] SOP-005.2 — After 005.1, enforce linked GitHub operator identity on all admin routes. Prove the T5 access matrix and revoked-session behavior. Repeat the matrix when adding endpoints.
- [ ] SOP-005.3 — After 005.2, implement monitor listing and settings changes with atomic audit, CSRF safeguards and throttling. Verify invalid requests, unchanged updates and failed batches.
- [ ] SOP-005.4 — After 005.2, implement cursor-based incident and audit history. Verify stable ordering, ties, invalid cursors, page limits and private cache headers.

## SOP-006 · Operator experience

R5–R7 · T5–T7 · Depends on SOP-004.2 and SOP-005.3. History views also require SOP-005.4.

- [ ] SOP-006.1 — Implement the Concept 03 shell, GitHub sign-in, logout and operator settings. Test denied access and distinguish desired simulation settings from measured state.
- [ ] SOP-006.2 — After 006.1, build metrics, latency, availability and check history using typed requests. Verify selected windows, gaps and missing comparison data. Omit HTTP codes unavailable from the API.
- [ ] SOP-006.3 — After 006.2 and 005.4, implement incident investigation and recovery details. Verify open incidents remain visible across range changes.
- [ ] SOP-006.4 — After 006.3, complete audit view and security review. Capture both themes at all T7 widths, verify keyboard access, public export hygiene and operator restrictions.

## SOP-007 · Release and evidence

R8 · T8 · Prepare after SOP-001.2. Production requires all preceding parent tasks complete.

- [ ] SOP-007.1 — Prepare manual-only release workflow and recovery instructions. Verify main-only dispatch, exact SHA, release serialization, secret isolation and refusal on pending migrations. Keep production disabled until authorized.
- [ ] SOP-007.2 — After 007.1 and all preceding tasks, review free-tier usage, configure authorized production bindings, domain, OAuth callback and secrets. Check pending SQL and apply reviewed additions manually. Record migration state and recovery plan.
- [ ] SOP-007.3 — After 007.2, operator dispatches the release. Capture the SHA, Worker versions, smoke results, fresh scheduled check and authorized login/logout evidence. Rehearse rollback between compatible versions and verify the restored state.
- [ ] SOP-007.4 — After 007.3, demonstrate failure and recovery on the controlled demo. Finish healthy. Complete the README, architecture diagram, incident report, measured usage and release notes. Tag v1.0.0 only after verified acceptance and authorization.

## Evidence log

Append one row per attempt. Use local revision or PR URL, exact commands or manual observations, pass/fail/blocked outcome and remaining gaps. Exclude credentials and private data.

| Step | Revision | Checks and results | Follow-up |
|---|---|---|---|
