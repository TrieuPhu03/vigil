# Vigil | pnpm workspace

Follow [API design](API.md) for the types-only web dependency on `@vigil/api/rpc`. Emit API declarations before building web. The static export remains a prerequisite for Wrangler deployment.

Target one public GitHub portfolio repository with a pnpm workspace under [dev and main workflow](GIT_CICD.md). Keep the root package and internal workspace packages marked private to prevent npm publication. Start with pnpm scripts and filters. Introduce a task runner only if CI needs caching or a more complex build graph.

## Planned layout

```text
vigil/
├── package.json                 # private, packageManager pinned to pnpm@12.29.0
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── apps/
│   ├── web/                     # @vigil/web
│   │   ├── package.json
│   │   ├── next.config.ts       # output: "export", trailingSlash: true
│   │   └── src/                 # App Router, Tailwind, shadcn/ui
│   ├── api/                     # @vigil/api
│   │   ├── package.json
│   │   ├── wrangler.jsonc       # public Worker, D1, Cron, DEMO, static assets
│   │   ├── drizzle.config.ts
│   │   ├── drizzle/migrations/
│   │   └── src/                 # Hono, Better Auth, db/, jobs/, modules/
│   └── demo/                    # @vigil/demo
│       ├── package.json
│       ├── wrangler.jsonc       # private Worker
│       └── src/index.ts
└── packages/
    └── contracts/               # @vigil/contracts
        ├── package.json
        └── src/index.ts         # public Zod schemas and inferred API types
```

Root pnpm-workspace.yaml

```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

## Boundaries

Use the [Concept 03 design system](DESIGN_SYSTEM.md) for the public status page and operator dashboard in `apps/web`.

Follow the [backend architecture](ARCHITECTURE.md) for module ownership, layers and Cron coordination.

- Give each package its listed name and set private to true. Commit a single root lockfile. Use pnpm install at the root and pnpm install --frozen-lockfile in CI.
- Declare `"@vigil/contracts": "workspace:*"` in web and api. Export the contracts source entry from its package.json and include it in Next.js transpilePackages. Declare Zod in contracts. Keep imports one-way from the apps to contracts.
- Keep Drizzle, D1 bindings, credentials and server auth configuration inside api. The web app uses the Better Auth React client. See [authentication](AUTH.md) and [database](DATABASE.md).
- Keep UI components in web until another frontend needs them. Keep demo independent. Invoke it through the DEMO service binding.
- Deploy two Workers. The public API Worker also serves the web export. In apps/api/wrangler.jsonc set assets.directory to `../web/out` and assets.run_worker_first to `["/api/*"]`. The private demo Worker has workers_dev and preview_urls disabled and no public route.

## Commands after SOP-002 (both Workers configured)

From the repository root, once dependencies and package scripts exist, build web before starting the integrated local stack.

```sh
pnpm install
pnpm --filter @vigil/api run build:types
pnpm --filter @vigil/web run build
pnpm --filter @vigil/api exec wrangler dev -c wrangler.jsonc -c ../demo/wrangler.jsonc --test-scheduled
```

During SOP-001.1, omit the second config and --test-scheduled from the Wrangler command. Use the Wrangler origin for GitHub OAuth and API tests. Rebuild web after changes and restart Wrangler to refresh assets. For UI-only development run `pnpm --filter @vigil/web run dev`.

In CI, verify each app and contracts, build web, check that apps/web/out/index.html exists, and apply local migrations before integration tests. Deploy demo before api for the first release. Check the public page, /api/health and a denied anonymous admin request.
