# Vigil | Database implementation prompt

Use Cloudflare D1 with Drizzle ORM for both the Hono API and [Better Auth](AUTH.md). Use the SQLite dialect. Keep database access in the Worker. Browser code calls the API and receives only public or authorized response fields.

Follow the [pnpm workspace layout](STRUCTURE.md). Paths below are relative to `apps/api`. Run the pnpm commands from the repository root.

## Runtime

Install `drizzle-orm`, `better-auth` and `@better-auth/drizzle-adapter` as runtime dependencies. Install compatible versions of Drizzle Kit, Wrangler and the Better Auth CLI as development tools and commit the lockfile.

Example wiring inside the Worker auth factory, assuming the generated schema lives alongside this module in schema/auth.ts and exports the default model names.

```ts
import { drizzle } from "drizzle-orm/d1"
import { drizzleAdapter } from "@better-auth/drizzle-adapter"
import * as authSchema from "./schema/auth"

export function createDatabase(binding: D1Database) {
  const db = drizzle(binding)
  const authDatabase = drizzleAdapter(db, {
    provider: "sqlite",
    schema: authSchema,
  })
  return { db, authDatabase }
}
```

Call `createDatabase(env.DB)` inside the Worker. Use `db` for application queries and pass `database: authDatabase` to Better Auth. Keep GitHub OAuth and authorization rules from AUTH.md.

## Schema and migrations

Apply the [scheduled workflow rules](ARCHITECTURE.md) when writing checks and incident transitions.

1. Generate `src/db/schema/auth.ts` using the [Better Auth CLI](https://better-auth.com/docs/adapters/drizzle) with the Drizzle adapter. Use a CLI-loadable config sharing runtime auth options without importing a live Worker binding. Keep generated auth tables separate from handwritten application models. Regenerate when changing plugins.
2. Define monitors, checks, incidents and audit logs in `src/db/schema/app.ts` using sqlite-core. Enforce a unique sample per monitor and scheduled slot and at most one unresolved incident per monitor. Use indexed time ranges for history.
3. Configure drizzle.config.ts with dialect `sqlite`, schema `./src/db/schema/*.ts` and out `./drizzle/migrations`. Run `pnpm --filter @vigil/api exec drizzle-kit generate`. Review SQL and commit migration files and snapshots.
4. In the Wrangler D1 binding set `migrations_dir` to `drizzle/migrations`. For nested output also set `migrations_pattern` to `drizzle/migrations/*/migration.sql`. For top-level SQL files use the default pattern. Confirm discovery with `pnpm --filter @vigil/api exec wrangler d1 migrations list vigil-db --local`.
5. Apply with `pnpm --filter @vigil/api exec wrangler d1 migrations apply vigil-db --local`. Test fresh creation, upgrades, sign-in, logout, denied admin access and duplicate sample handling. Verify a second migration listing has no pending changes.
6. Review the remote migration list and apply approved changes with Wrangler using `--remote` during deployment. Use Wrangler as the only migration runner. Do not mix in Drizzle push, Drizzle migrate or a separate Better Auth migration history.

References — [Drizzle on D1](https://orm.drizzle.team/docs/connect-cloudflare-d1) and [D1 migrations](https://developers.cloudflare.com/d1/reference/migrations/).
