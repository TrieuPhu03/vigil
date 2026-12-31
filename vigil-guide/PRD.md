# Vigil | Product requirements

**Stage** — Approved planning baseline. Implementation is pending. [TASKS.md](TASKS.md) records delivery evidence.

## Problem and outcome

A visitor needs to tell whether demo checkout is available and whether the monitoring data is fresh. A solo operator needs to explain when an outage started, what changed and when it recovered. Build a reproducible portfolio demo on the Cloudflare free tier using the existing domain.

Monitor one controlled Worker through a private service binding. This measures internal service responses. Label the simulation clearly. It cannot establish public internet reachability or a production SLA.

## Acceptance criteria

| ID | User need | Observable result |
|---|---|---|
| R1 | Developer verifies the installation | A static Next.js page calls the same-origin typed health route. The UI shows loading, success and recoverable failure. OpenAPI describes the route. |
| R2 | Operator trusts scheduled observations | Every five minutes one active monitor produces at most one observation per UTC slot. Paused targets are skipped. Late or duplicate results leave newer state intact. |
| R3 | Operator identifies a real transition | First demo 503 opens one incident. Repeated 503s and checker errors preserve it. First subsequent 200 closes it. A failed write leaves neither a partial check nor a partial transition. |
| R4 | Visitor knows what is happening now | Anonymous status shows the simulation label, state, last check, 24-hour history, uptime, coverage and recent incidents. No data, stale data, checker failure and pause remain distinguishable. |
| R5 | Only the designated operator controls the simulation | Sign in with GitHub through Better Auth. A valid session plus the configured linked GitHub ID permits admin access. Anonymous and wrong-account requests return 401 and 403 respectively. Logout revokes access. |
| R6 | Operator can explain changes | Update the label, pause or simulate failure. Persist each actual settings change with its audit record. Show saved settings separately from the last observed outcome. |
| R7 | Operator investigates the incident | Concept 03 provides time windows, latency chart, availability intervals, check results and expandable incident history. Keyboard and mobile users can reach the same information. |
| R8 | Maintainer can release safely | PR checks reject failures. A merge cannot deploy. An operator can release a verified main commit, check production and recover the previous compatible Worker version. |

## Measurement and constraints

- Observe HTTP 200 as up, demo 503 as down and ambiguous results as checker errors. Availability is up divided by up plus down. Exclude errors and missing slots. If there are no valid checks, show “No data”.
- Display coverage separately. Expected slots for 24, 12 and 6 hours are 288, 144 and 72. Preserve gaps. Incident duration spans observed failure to observed recovery at five-minute sampling precision.
- Keep the public response bounded to 288 samples and five recent incidents. Show stale after more than ten minutes without a fresh result. Apply [API](API.md) state precedence and [design](DESIGN_SYSTEM.md) rules for incomplete comparison data.
- Target 30 days of raw samples with bounded cleanup. Keep incident summaries and avoid sensitive audit payloads. Check measured CPU, D1 usage and build storage before expanding. Incremental hosting and CI budget is $0. Existing domain renewal is separate.
- Use the [workspace](STRUCTURE.md), [module boundaries](ARCHITECTURE.md), [security controls](SECURITY.md) and [test plan](TESTING.md) as release constraints.

## Demo acceptance

Start healthy. Enable the failure flag, observe two failed slots and one open incident, then disable the flag. Show the next successful check, one resolved incident and both audit entries. Open an anonymous session and confirm it can see the status but cannot change the target. Finish healthy.

## Scope after MVP

Optional Discord notifications are best effort after commit. Defer durable retries, arbitrary external targets, teams, payments, long-term trend analysis, additional identity providers, a permanent staging environment and automatic production delivery. Revisit scope and budget before enabling any extension.
