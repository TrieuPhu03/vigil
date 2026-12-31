# Vigil | Security plan

This is a control and verification plan. No control has been tested in the application yet. Use [AUTH.md](AUTH.md) for identity configuration, [API.md](API.md) for wire contracts and [TESTING.md](TESTING.md) for evidence.

## Trust boundaries

Treat browsers, user-supplied labels, external identity responses and PR code as untrusted inputs. The exported UI is public. Hono authorizes each privileged operation before invoking a service. Only the Worker accesses D1 and the private demo binding. The optional outgoing Discord webhook receives a minimal incident summary. The operator controls production release credentials.

| Risk | Required behavior | Test |
|---|---|---|
| Account gains operator access by signing in | Match the session user's linked GitHub provider ID and numeric account ID. Fail closed for missing settings, missing links or mismatch. Never infer permission from username, email or signup order. | T5 |
| Unauthorized settings change | Verify the session and operator first, then exact configured Origin, JSON media type and allowed body keys. Preserve Better Auth's own state, origin and CSRF checks. Use same-origin browser requests. | T5, T6 |
| Leaked session or private data | Require HTTPS and secure HttpOnly session cookies in production. Revoke on logout. Set no-store on private responses and errors. Project public fields explicitly. | T4, T5 |
| Arbitrary outbound requests | Accept only the configured private DEMO binding. Keep its public routes and previews disabled. Reject target URLs and never forward browser credentials. | T2, T6 |
| Unsafe input or data exposure | Validate strict Zod inputs on the server. Use bound Drizzle queries, escape rendered labels, keep messages generic and audit only allowlisted fields. | T4, T6 |
| Duplicate jobs or partial writes | Enforce unique slot and open-incident constraints. Commit the check and transition atomically. Deliver optional notifications after commit. | T3 |
| Resource exhaustion | Bound query windows, pagination and cleanup size. Rate-limit auth and mutations, return 429 on exhaustion and handle throttling without retry loops. Verify limits on the deployed tier. | T4, T6, T8 |
| Untrusted build or credential exposure | Keep PR jobs unprivileged. Use read-only repository permissions by default, pinned actions and reviewed lockfile changes. Protect deployment credentials independently of the manual trigger. | T8 |

## Secrets and data handling

| Material | Location | Rule |
|---|---|---|
| BETTER_AUTH_SECRET, GITHUB_CLIENT_SECRET, optional DISCORD_WEBHOOK_URL | Ignored apps/api/.dev.vars locally, Cloudflare Worker secrets in production | Separate local and production values. No NEXT_PUBLIC_ prefix. |
| BETTER_AUTH_URL, GITHUB_CLIENT_ID, OPERATOR_GITHUB_ID | Environment-specific Worker configuration | Verify the canonical origin and authorized account before enabling admin actions. |
| CLOUDFLARE_API_TOKEN and account ID | Trusted GitHub production deployment settings | Scope access to required resources. Isolate migration credentials from deployment when possible. Never expose either to PR tests. |

Ignore real environment files, local Wrangler state, database exports, authentication traces and session fixtures. Commit examples with placeholders only. Before publication, inspect tracked files and history for secrets and personal information. Keep the GitHub OAuth scope minimal. Use a separate local OAuth app.

Log task ID, UTC slot, status class, sanitized error category and incident ID when relevant. Exclude tokens, cookies, authorization headers, raw callback URLs, webhook URLs, database dumps and raw request bodies. Protect D1 exports as sensitive data. Apply a tested content security policy and anti-framing, referrer and content-type headers to the appropriate static and API responses.

## Response and recovery

1. Stop affected releases or disable the affected integration. Identify the exposed resource without reposting the secret.
2. Revoke or rotate compromised credentials at their issuer. For session exposure, invalidate affected sessions. Follow Better Auth's documented rotation procedure for the installed version.
3. Inspect deployment and audit history. Restore a compatible known-good Worker if necessary. Handle D1 recovery separately using a reviewed recovery plan.
4. Verify access denial, fresh sign-in, public status and scheduled checks. Record the UTC timeline, impact, mitigation and a regression test before resuming releases.

For a suspected vulnerability, use a private maintainer channel. Keep sensitive details out of public issues. Configure a private reporting channel before inviting external reports.

References — [Better Auth security](https://better-auth.com/docs/reference/security), [OWASP CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [GitHub secure use](https://docs.github.com/en/actions/reference/security/secure-use) and [D1 batch semantics](https://developers.cloudflare.com/d1/worker-api/d1-database/).
