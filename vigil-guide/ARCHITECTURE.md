# Vigil | Backend architecture

The [REST API design](API.md) defines HTTP contracts, typed frontend calls and OpenAPI generation. Cron uses the same service layer directly.

Use a feature-based modular monolith in `apps/api`. The HTTP and scheduled entry points share the same services. The private demo Worker is a monitored target. See [workspace structure](STRUCTURE.md) and [database conventions](DATABASE.md).

## Module boundaries

```text
apps/api/src/
  index.ts                    Worker fetch and scheduled exports
  jobs/scheduled.ts           Cron adapter and orchestration
  modules/
    monitors/                 Schedule, probe and check history
    incidents/                Open and resolve rules, incident history
    notifications/            Discord formatting and delivery
  db/                         Drizzle connection, schema and batch execution
```

Each module exposes a public API through index.ts. Routes validate HTTP inputs, services apply business rules, and repositories build queries for the module's tables. Add an outbound client only where needed, such as notifications/discord.ts. A Cron-only operation needs no HTTP route.

The job imports module public APIs and coordinates the workflow through direct TypeScript calls. It never calls internal HTTP endpoints or imports another module's repository. Keep internal workflow types inside apps/api. Only browser-facing contracts belong in packages/contracts. No event broker or circular module imports.

## Scheduled workflow

```mermaid
sequenceDiagram
    participant J as jobs/scheduled.ts
    participant M as monitors
    participant I as incidents
    participant D as D1
    participant N as notifications
    J->>M: listDue(slot)
    M-->>J: Active monitors due in this slot
    loop Each due monitor
        J->>M: check(monitor, slot)
        M-->>J: Observation
        J->>M: prepareRecord(observation)
        M-->>J: Conditional check write
        J->>I: prepareTransition(observation)
        I-->>J: Conditional incident write and result decoder
        J->>D: Commit both writes in one batch
        D-->>J: Committed statement results
        J->>I: Decode actual transition
        I-->>J: opened, resolved or unchanged
        opt Opened or resolved and Discord enabled
            J->>N: sendDiscord(transition)
            N-->>J: Delivery result
        end
    end
```

Derive the five-minute slot from the scheduled event timestamp, in UTC Unix seconds. Exclude paused targets. Start with one private service. The job owns sequencing and per-monitor error isolation. It does not interpret HTTP codes or decide whether to open an incident.

Illustrative orchestration for one monitor, with dependencies provided by the Worker entry point.

```ts
const observation = await monitors.check(monitor, slot)
const record = monitors.prepareRecord(observation)
const plan = incidents.prepareTransition(observation)
const [, result] = await db.batch([record, plan.statement])
const transition = plan.decode(result)
if (transition.kind !== "unchanged" && discordEnabled) {
  await notifications.sendDiscord(transition)
}
```

## Decision table

| Observation | No open incident | Already open |
|---|---|---|
| Healthy (demo HTTP 200) | Unchanged | Resolve and notify |
| Down (demo HTTP 503) | Open and notify | Unchanged |
| Checker error or ambiguous response | Unchanged | Keep open |
| Duplicate or older slot | Unchanged | Unchanged |

Monitors owns the classification and records checker errors as unknown availability. Incidents owns the table above. Notifications receives only a committed opened or resolved event with monitor ID, incident ID and transition time. It never interprets raw samples.

## Consistency and failure handling

- Use a [D1 batch](https://developers.cloudflare.com/d1/worker-api/d1-database/) per monitor. Its first statement conditionally inserts a newer sample. Its second statement updates incident state only if the first insert succeeded. Use a same-batch guard such as SQLite changes() = 1 and verify that guard against local D1 before release. A duplicate with a different outcome must never overwrite the first result. Keep unique constraints as a backstop.
- Return the changed incident row from the conditional write. Zero rows means unchanged. Avoid a read-then-write decision outside the batch. For an unknown observation use a no-op conditional statement. Keep network I/O outside the batch.
- A database failure rolls back the check and transition together. Report the failed monitor, continue other monitors and surface a failed run after processing. A probe exception instead becomes an error observation.
- Discord is optional and best effort for the MVP. Log delivery failure with incident ID and event type, never the webhook URL. Do not roll back an incident or rerun a probe to retry delivery. A crash after commit can lose an alert. If durable retries become necessary, persist an outbox entry in the same batch and retry separately.

## Acceptance checks

1. Feed 200, 503, 503, checker error, 200 in successive slots. Expect one incident, one open alert and one recovery alert when enabled.
2. Replay a slot concurrently with conflicting outcomes. Expect one sample, no conflicting transition and at most one delivery attempt for that transition.
3. Submit an older 503 after recovery. The incident stays resolved.
4. Fail the second batch statement. Neither write persists and no notification runs.
5. Simulate Discord failure. The incident persists and the next monitor still runs.
6. Pause a monitor. No probe, new sample, transition or notification occurs while paused.
