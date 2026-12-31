# Vigil | Test plan

**Execution status** — Planned. The workspace has no application test suite yet. Record actual results in [TASKS.md](TASKS.md). See [PRD.md](PRD.md) for acceptance criteria.

## Test layers

- Use Vitest for deterministic domain cases. Inject the UTC clock, probe and optional notification client. Reproduce a defect before changing code. Start with failing tests for auth, migrations and incident transitions.
- Run Hono integration tests against disposable local D1 with the actual schema and private service binding. Mock external identity and notification boundaries. Keep test identities isolated from the deployable Worker.
- Run Playwright Chromium against Wrangler serving the exported Next.js build. Run broader browser and layout checks locally. No production credentials, remote D1, real Discord sends or live OAuth in PR jobs.
- For release smoke tests, use read-only production checks and an authorized operator session for private verification. Never automate a public outage as part of deployment.

## Acceptance matrix

| Case | Requirement | Inputs and expected outcome |
|---|---|---|
| T1 | R1 | From a clean install, emit API declarations, build web, verify out/index.html, GET health 200 and OpenAPI operation. Browser loading, success, network failure and retry work. |
| T2 | R2 | Apply migrations on empty D1 and an earlier fixture. Confirm sample data survives upgrade and rerun has no pending SQL. Only the bound private target responds. Paused monitor makes zero probe calls. |
| T3 | R2, R3 | Run the transition sequence below plus duplicate, late, concurrent and forced write failure cases. Confirm bounded retention preserves recent samples and incident summaries. |
| T4 | R4 | Validate public responses against Zod. Empty data is unknown. Fresh error is unknown. Exactly ten minutes old is still fresh, then stale. Paused takes priority. Enforce response limits and absence of private fields. |
| T5 | R5 | Anonymous admin request returns 401. Signed-in wrong account, missing provider link or unset operator ID grants no access. Correct operator succeeds. Reject invalid OAuth state and expired sessions. Logout prevents reuse. Check no-store and sanitized errors. |
| T6 | R6 | Operator PATCH with missing or wrong Origin returns 403, unsupported media 415, empty or unknown fields 400, unknown monitor 404 and throttled request 429. Accept valid changes once. Confirm no audit entry for no-op and no partial state on failure. |
| T7 | R7 | Verify 6h, 12h and 24h filters, comparison visibility, Average/Peak, keyboard timeline, history pagination, incident expansion and recovery. Test both themes at 360, 768 and 1280 px. |
| T8 | R8 | Check both PR targets. Reject a feature PR to main or a dev branch from another repository targeting main. A failing PR blocks merge. Work → dev and dev → main merges leave production unchanged. Reject non-main and superseded dispatches. Check artifact secret hygiene, deployment size and pending migrations. Run the release and rollback checks in GIT_CICD.md. |

## Deterministic incident fixture

Use the same monitor and five-minute slots. Timestamps below are UTC. Expected notifications count only when a fake notifier is enabled.

| Time | Observation | Expected result |
|---|---|---|
| 10:00 | 200 | One up check, no incident |
| 10:05 | 503 | One open incident, one open event |
| 10:05 replay | 200 | First sample retained, unchanged |
| 10:10 | 503 | Same incident, no second alert |
| 10:15 | Probe error | Unknown state, incident remains open |
| 10:20 | 200 | Resolve once, observed duration 15 minutes |
| 10:10 replay | 503 | Remains resolved |

Expect five persisted checks, four valid results and 50% uptime. Coverage for this five-slot fixture is 4/5. For a full 24h response containing only these samples, coverage is 4/288. No valid samples means null uptime. A missing latency must never become zero.

In separate cases, race conflicting results for one slot, fail the second D1 statement and reject a webhook delivery. Assert one accepted observation per slot, atomic rollback on database failure and preserved incident state on delivery failure. Run the actual local D1 batch to prove the chosen SQL guard.

## Execution and evidence

1. Inspect package scripts before use. Bootstrap with pnpm install locally. CI uses the frozen lockfile. Follow [workspace order](STRUCTURE.md) and [local migrations](DATABASE.md). Run the foundation checks with the API Worker alone until the demo is ready.
2. During development run the affected tests. Before merge use the [CI sequence](GIT_CICD.md) for all implemented capabilities. Make skipped and failed checks visible. Run no remote commands in PR verification.
3. Record task ID, commit or local revision, exact commands, outcome, uncovered cases and sanitized evidence. Save screenshots for UI changes. A local run does not establish a successful remote deployment.
4. After an authorized release verify HTTPS, public status, private-route denial, a fresh Cron slot and the previously recorded rollback target. On the first deployment record a baseline before rehearsing recovery with a later compatible version.
