# Vigil

Vigil is an uptime monitoring and incident management project for a simulated checkout service. Visitors will be able to see whether checkout is available and how recently it was checked. An operator will be able to simulate an outage and trace it from the first failed check through recovery.

**Project status** — This repository currently contains the design and implementation plan. There is no runnable application yet. The [first task](vigil-guide/TASKS.md), `SOP-001.1`, connects a static Next.js page to a local `GET /api/health` endpoint and tests success, failure, and retry.

## A sample incident

The planned monitor checks a private Cloudflare Worker every five minutes. Here is how Vigil should handle a simulated outage.

| Time (UTC) | Observation | Incident history |
| --- | --- | --- |
| 10:00 | Checkout returns 200 | Healthy |
| 10:05 | Checkout returns 503 | Open one incident |
| 10:10 | Checkout returns 503 again | Keep the same incident open |
| 10:15 | The checker fails to get a result | Show an unknown status and keep the incident open |
| 10:20 | Checkout returns 200 | Resolve the incident after 15 minutes of observed downtime |

The public status page will show **uptime** and **coverage** separately. In this example, two of four valid responses succeeded (50% uptime), and four of five scheduled checks returned a valid response (80% coverage). A missing result leaves a gap in the chart.

The demo measures responses over a private service binding. It cannot establish whether public internet users can reach checkout.

## Planned architecture

| Workspace | Responsibility |
| --- | --- |
| `apps/web` | Static Next.js public status page and operator dashboard using Tailwind CSS and shadcn/ui |
| `apps/api` | Hono on Cloudflare Workers serving the web export and REST API, running scheduled checks, and storing results in D1 through Drizzle |
| `apps/demo` | Private checkout Worker with controlled success and failure responses |
| `packages/contracts` | Shared Zod schemas for validation, TypeScript types, and OpenAPI generation |

The browser will call the API through Hono RPC on the same origin. Better Auth will handle GitHub sign-in. Only the designated operator will be able to pause checks or simulate failures. Each settings change will have an audit record.

## Project guides

The planning documents describe the intended implementation and acceptance criteria.

- [Product requirements](vigil-guide/PRD.md) and [interface design](vigil-guide/DESIGN_SYSTEM.md)
- [Architecture](vigil-guide/ARCHITECTURE.md), [API contracts](vigil-guide/API.md), and [database](vigil-guide/DATABASE.md)
- [Security controls](vigil-guide/SECURITY.md) and [test plan](vigil-guide/TESTING.md)
- [Roadmap](vigil-guide/ROADMAP.md), [implementation tasks](vigil-guide/TASKS.md), and [release workflow](vigil-guide/GIT_CICD.md)
