# Vigil | API design

**Status** — Accepted design for the MVP. Routes and code below are implementation targets. No server or generated specification ships with this guide.

Expose one REST API over HTTPS. Next.js uses Hono's typed HTTP client to call the same URLs that other clients can use with fetch or curl. Generate the OpenAPI document from Zod schemas and route metadata. The browser does not download the specification to make requests.

| Concern | Owner |
|---|---|
| Wire format and validation | Zod schemas in `packages/contracts` |
| Methods, paths, status codes, security and OpenAPI metadata | `createRoute` in each API module |
| Business rules and data access | Module services and repositories |
| Typed browser calls | `hc<AppType>` from `hono/client` in `apps/web` |
| Login, OAuth callback, sessions and logout | [Better Auth](AUTH.md) client and handler |
| Scheduled work | [Cron orchestrator](ARCHITECTURE.md) calling module services directly |

## MVP routes

Use the existing same-origin `/api` prefix. Keep the health and auth URLs stable. Use JSON, camelCase keys, opaque string identifiers, UTC ISO 8601 timestamps and integer milliseconds for latency. The initial release has one private demo target. Clients cannot supply URLs.

| Method and path | Operation ID | Access | Success |
|---|---|---|---|
| GET /api/health | getHealth | Public | 200 with `{"ok":true}` for Worker liveness |
| GET /api/status | getStatus | Public | 200 with the public service summary, 24-hour chart and recent incidents |
| GET /api/admin/monitors | listMonitors | Operator | 200 with monitor settings and latest observations |
| PATCH /api/admin/monitors/{id} | updateMonitor | Operator | 200 with updated settings |
| GET /api/admin/incidents | listIncidents | Operator | 200 with paginated incident history |
| GET /api/admin/audit | listAuditEntries | Operator | 200 with paginated operator actions |

The plural monitor route replaces the early draft's singular `/api/admin/monitor`. Keep `/api/auth/*` owned by Better Auth. Serve the generated application specification at `GET /api/openapi.json`. Exclude the auth handler, documentation route and internal jobs from the application RPC type and specification.

### Public status

Example of the first request before Cron has produced a sample.

```json
{
  "monitor": { "id": "demo", "label": "Demo checkout", "simulated": true },
  "state": "unknown",
  "lastCheckedAt": null,
  "latencyMs": null,
  "summary": { "windowHours": 24, "uptimePercent": null, "validChecks": 0, "expectedChecks": 288 },
  "samples": [],
  "recentIncidents": []
}
```

- State is one of `up`, `down`, `unknown`, `stale` or `paused`. Paused takes precedence. No sample means unknown. A sample older than ten minutes means stale. A fresh checker error means unknown. An open incident can coexist with an unknown state.
- Return at most 288 samples in ascending time order. Each has `checkedAt`, `outcome` (up, down or error) and nullable `latencyMs`. Leave gaps for missing slots. Compute uptime from up and down only. Display coverage separately as validChecks / expectedChecks for the full window.
- Return at most five recent incidents, newest first, with `id`, `startedAt` and nullable `resolvedAt`. Map explicit public fields. Never serialize raw database rows, webhook details, account IDs or internal error messages.

### Operator resources

- Each monitor includes `id`, `label`, `paused`, `simulateFailure`, `state` and nullable `lastCheckedAt`. The PATCH response describes saved settings. Only a new probe changes the measured outcome.
- Require a JSON object with at least one of `label` (trimmed, 1–60 characters), `paused` (boolean) or `simulateFailure` (boolean, demo only). Reject unknown keys. Accept explicit values instead of toggle commands. Record actual changes and the audit entry in one batch. A repeated identical PATCH creates no second audit event.
- Incidents and audit accept optional `limit` (integer 1–50, default 20) and opaque `cursor`. Return `{ items, nextCursor }` with null at the end. Order by timestamp then ID descending for stable pagination. Incidents include the public incident fields and `monitorId`. Audit entries include `id`, `at`, `actor`, `action` and `monitorId`. Use a display label for the actor.

## Errors and security

Use this error shape for application routes, including validation and middleware failures.

```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Label must contain 1 to 60 characters."
  }
}
```

| Status | Code | Client action |
|---|---|---|
| 400 | INVALID_INPUT | Correct invalid JSON, fields or cursor |
| 401 | UNAUTHENTICATED | Offer sign-in |
| 403 | FORBIDDEN | Show access denied |
| 404 | NOT_FOUND | Refresh the resource list |
| 415 | UNSUPPORTED_MEDIA_TYPE | Send application/json for the mutation |
| 429 | RATE_LIMITED | Respect Retry-After when present |
| 500 | INTERNAL_ERROR | Show a retry option without exposing internals |

Check session and operator access before parsing admin inputs. For PATCH require the exact configured Origin, JSON content type and the existing CSRF protections. Use `Cache-Control: no-store` on private responses including errors. In OpenAPI, register a cookie security scheme matching the actual Better Auth session cookie for the target environment. Attach it to every operator operation and describe the operator check. The schema documents access requirements. Hono middleware enforces them.

## Implementation pattern

Keep plain Zod schemas in contracts. Use one compatible Zod version throughout the workspace. Define each path once on the server and retain the return value of the chained route registrations so RPC inference includes every endpoint.

### 1. Shared schema in packages/contracts/src/index.ts

```ts
import { z } from "zod"

export const HealthResponse = z.object({ ok: z.literal(true) })
export const MonitorPatch = z.strictObject({
  label: z.string().trim().min(1).max(60).optional(),
  paused: z.boolean().optional(),
  simulateFailure: z.boolean().optional(),
}).refine(value => Object.keys(value).length > 0, {
  message: "Provide at least one setting.",
})
```

### 2. Minimal route in apps/api/src/routes.ts

```ts
import { OpenAPIHono, createRoute } from "@hono/zod-openapi"
import { HealthResponse } from "@vigil/contracts"

const health = createRoute({
  method: "get",
  path: "/api/health",
  operationId: "getHealth",
  responses: {
    200: {
      description: "Worker is running",
      content: { "application/json": { schema: HealthResponse } },
    },
  },
})

export const routes = new OpenAPIHono()
  .openapi(health, c => c.json({ ok: true } as const, 200))

export type AppType = typeof routes

routes.doc("/api/openapi.json", {
  openapi: "3.0.3",
  info: { title: "Vigil API", version: "1.0.0" },
})
```

Extend the chain with module routers. Use OpenAPI path syntax `{id}` for parameters and `c.req.valid("json")` for validated input. Add the shared error schema to applicable status codes. Normalize validation errors with a default hook and handle malformed JSON separately. Declare responses with explicit status codes. Test actual response bodies against Zod because OpenAPI declarations alone do not validate handler output. Document refinements such as the nonempty PATCH constraint explicitly.

### 3. Browser client in apps/web/src/lib/api.ts

```ts
import { hc } from "hono/client"
import type { AppType } from "@vigil/api/rpc"

const api = hc<AppType>("/")

export async function getHealth() {
  const response = await api.api.health.$get()
  if (!response.ok) throw new Error("Health check failed")
  return response.json()
}
```

Use the client from Client Components or TanStack Query functions after hydration. The route type already contains `/api`. Keep the base at the origin root to avoid duplicating the prefix. For the full client, narrow responses by status and handle unexpected HTML or network errors separately. Use a relative same-origin URL through Wrangler for integration testing.

### 4. Workspace and CI

- Enable strict TypeScript in web and api. Keep Hono versions aligned. Expose `@vigil/api/rpc` as a types-only package export pointing to the emitted route declaration. Add `@vigil/api` as a workspace devDependency of web. Generate API declarations before web type-check and build. Keep Worker runtime imports out of web and contracts.
- Register routes without requiring live secrets or a database connection at import time. Generate the spec in CI from that same registry. Validate it and assert the six method/path pairs above, unique operation IDs and security metadata. Never maintain a second handwritten OpenAPI file.
- Run positive and negative requests through Hono. Cover empty PATCH, unknown fields, malformed JSON, anonymous 401, wrong-account 403, missing origin, missing monitor, no-op PATCH, cursor ties and public field filtering.
- Run the same health check through curl and the typed browser client. Confirm identical JSON and status. Verify that the static build contains no Worker modules or secrets. Review breaking changes to paths, status codes and response shapes before merging.

References — [Hono RPC](https://hono.dev/docs/guides/rpc) and [Hono Zod OpenAPI](https://hono.dev/examples/zod-openapi).
