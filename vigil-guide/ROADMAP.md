# Vigil | Delivery roadmap

**Planning baseline.** Allow roughly eight weeks at 7–10 hours per week as a starting estimate. Use evidence to decide when to advance. No implementation or release milestone has been reached. See [TASKS.md](TASKS.md) for live progress and [PRD.md](PRD.md) for scope.

| Target | Suggested window | Work | Exit evidence |
|---|---|---|---|
| v0.1.0 | Week 1 | SOP-001 · Local health slice and basic automated PR checks | Typed browser call works, static export builds, failing PR check demonstrated |
| v0.2.0 | Week 2 | SOP-002 · D1 and private demo | Repeatable migration, working private binding |
| v0.3.0 | Week 3 | SOP-003 · Cron, checks and incident lifecycle | Duplicate, late, unknown and recovery fixtures pass |
| v0.4.0 | Week 4 | SOP-004 · Public status | Anonymous visitor sees real local samples, coverage and current state |
| v0.5.0 | Week 5 | SOP-005 · Identity, operator controls and audit | Access matrix passes and changes are traceable |
| v0.6.0 | Week 6 | SOP-006 · Concept 03 overview and check history | Responsive charts and filters using API data |
| v0.7.0 | Week 7 | SOP-006 · Incident investigation | Operator can trace an incident through recovery |
| v0.8.0 | Week 7 | SOP-006 · Audit and security review | Audit history, privacy and keyboard checks pass |
| v0.9.0 | Week 8 | SOP-007 · Manual CD and operations | Verified deployment, next Cron slot and recovery rehearsal |
| v1.0.0 | After release gates | SOP-007 · Portfolio release | Healthy demo, documentation, test evidence and incident report |

These are planning targets. A version label never triggers production. Use [manual delivery](GIT_CICD.md) and tag only verified releases. If GitHub provisioning is pending, proceed with independent local work and keep remote checks visibly open.

## Scope control

Protect the complete path from a scheduled observation to a public incident and recovery. If time is tight, defer optional Discord delivery, extra integrations and longer history. Never trade away operator checks, migration safety or coverage accuracy. Revisit the schedule after the first green CI run and first measured Worker usage.
