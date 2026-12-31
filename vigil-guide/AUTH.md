# Vigil | Better Auth implementation prompt

The [application API](API.md) uses Hono RPC. Keep Better Auth routes on their own client and outside the application OpenAPI registry.

Better Auth owns OAuth callbacks, session persistence and cookie lifecycle. Apply the [security controls](SECURITY.md) to application routes.

- Follow the [pnpm workspace layout](STRUCTURE.md). Keep server auth and local Worker secrets in `apps/api` and the React client in `apps/web`.
- Use self-hosted Better Auth on Hono inside Cloudflare Workers. Keep the Next.js App Router static export. Use better-auth/react in a Client Component, with same-origin requests.
- Use GitHub as the only OAuth provider. Disable password login and alternate providers. Keep the public status page anonymous.
- Use the [Drizzle adapter](https://better-auth.com/docs/adapters/drizzle) with provider `sqlite`. Build the Drizzle client from the Worker DB binding and pass the generated auth schema to the adapter. Follow [DATABASE.md](DATABASE.md) for schema generation and migrations. Avoid a second session store. Never drop existing session data automatically.
- Enable Node compatibility for the Worker where required. For the earlier 2026-01-01 compatibility date add nodejs_compat. Configure the client IP header cf-connecting-ip for requests received through Cloudflare.
- Set BETTER_AUTH_URL to the canonical origin. Store BETTER_AUTH_SECRET and GITHUB_CLIENT_SECRET only on the server. Configure GITHUB_CLIENT_ID and OPERATOR_GITHUB_ID separately for each environment. Keep .dev.vars out of Git.
- Mount the Better Auth handler on /api/auth/*. Use separate GitHub OAuth apps for local Wrangler and production. Register http://localhost:8787/api/auth/callback/github and https://ops.example.com/api/auth/callback/github respectively. Replace the example host before deployment.
- Keep origin and CSRF checks enabled. Restrict trusted origins to the current deployment. Protect custom admin mutations separately and never cache private responses.
- For every /api/admin/* request, validate the server session, then verify that its user has a linked GitHub account whose providerId is github and accountId equals the configured numeric GitHub ID as a string. Fail closed when the setting or link is missing. Never compare the Better Auth user ID to the GitHub provider ID. Never grant operator rights to the first signup.
- Authentication and operator access are separate. The minimum policy permits only one operator. If sign-in itself must be operator-only, enforce that restriction at the provider identity check before creating a session and test it separately.
- Test anonymous status 200, anonymous admin 401, wrong account 403, operator success, rejected cross-origin mutation and revoked session after logout. Confirm that exported HTML and browser bundles contain no private data. Check Worker bundle size and CPU consumption on the free tier before release.

References: [Hono](https://better-auth.com/docs/integrations/hono), [Cloudflare](https://better-auth.com/docs/guides/cloudflare), [GitHub](https://better-auth.com/docs/authentication/github), [Drizzle on D1](https://orm.drizzle.team/docs/connect-cloudflare-d1).
