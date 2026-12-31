# Vigil | Dev and main workflow, automated CI and manual CD

**Accepted policy.** Implementation is pending. The target is one public GitHub portfolio repository. Publishing it requires a separate action after reviewing files and history. See [security controls](SECURITY.md) and [release tests](TESTING.md).

## Change path

Keep two long-lived branches. `dev` integrates completed work. `main` holds approved releases. Do not commit or push directly to either branch.

1. Check `git status -sb`. Preserve any pending edits and keep them with their intended task. From a clean working tree, sync local dev before creating a short-lived branch. For example, for the foundation task run these commands in order, stopping on any failure.

   ```sh
   git switch dev
   git pull --ff-only origin dev
   git switch -c feat/project-foundation
   ```

2. Commit on the work branch. Push that branch and open a PR with **base dev**. Link the [task](TASKS.md) in the PR body. Review the diff, generated files and migrations. If the PR conflicts, fetch origin and merge `origin/dev` into the work branch, resolve there, rerun checks and update the PR.
3. After green CI and self-review, squash merge the work branch into dev. Delete only the merged short-lived branch. After each merge, run `git switch dev`, `git pull --ff-only origin dev` and `git status -sb`. Confirm the tree is clean and `git rev-list --left-right --count dev...origin/dev` reports zero on both sides. Start the next branch from this updated dev.
4. If the fast-forward fails or local dev has unique commits, inspect `git log --left-right --oneline dev...origin/dev`. Preserve local work and reconcile it through a separate work branch before continuing. Avoid forced resets and force pushes.
5. When ready for release, open a **dev → main** PR from this repository. Use a merge commit to preserve shared history across releases. Keep dev. Neither merge deploys. The operator separately dispatches a release from main.

## Repository rules

Require PRs on dev and main. Enable the stable CI check on each after its first successful run. Set required approvals to zero for solo self-review. Block force pushes and deletion. Allow squash merges for work and merge commits for releases. Keep dev protected from automatic deletion. Validate the PR source and base in CI, including the source repository for dev → main. Reject a direct feature → main PR.

## Git conventions

- Keep main releasable. Name short-lived branches `<type>/<short-description>` in lowercase kebab-case, e.g. `feat/project-foundation`, `ci/pr-checks` or `fix/duplicate-incidents`.
- Use Conventional Commits for commit subjects, PR titles and squash titles, e.g. `feat(monitors): record scheduled checks`. Other common types are fix, test, docs, refactor, chore and ci.
- Keep SOP identifiers out of branch names and titles. Reference the step in the issue body, PR description and task evidence.
- In the PR, include the user-visible change, acceptance criteria, evidence, D1 impact, rollback steps and screenshots for UI changes. Review the full diff before merging. A solo developer should not require a second human approval.
- Use PRs for review and traceability. Keep GitHub Issues linked to [TASKS.md](TASKS.md) and use required checks on main. Avoid accidental publication of tokens, exports, environment files and logs, including in Git history.
- Record deployed commit SHA, Worker version IDs and applied migration names in the release summary. Tag a verified milestone such as v1.0.0 after smoke checks.

## Verification before release

Trigger CI on `pull_request` targeting either `dev` or `main` on open, update and reopen. Cancel superseded checks for the same PR. Start with one standard Ubuntu runner, read-only contents permission and a timeout. Use pinned tool versions, a frozen pnpm lockfile and reviewed full commit SHAs for external actions. Do not use production secrets in PR jobs or execute untrusted PR code in a privileged workflow.

1. Install with `pnpm install --frozen-lockfile`. Check formatting, lint, dependency findings and staged changes for secrets. Define each script in the workspace before requiring it.
2. Build the API type declarations before checking web. Type-check web, api, demo and contracts with strict settings. Validate generated OpenAPI and the public/private route boundary from [API.md](API.md).
3. Run Vitest for uptime, coverage and transitions. Apply [Drizzle migrations](DATABASE.md) to disposable local D1, then test upgrades, duplicate slots, concurrent checks and failed batches.
4. Build the static web export. Confirm `apps/web/out/index.html` exists. Start both Workers locally with the service binding. Run Playwright Chromium against Wrangler for status, denied admin access and simulated recovery. Use fixtures without live OAuth, Discord or remote D1.
5. Run a deployment dry run for both Workers, check output size and inspect public assets for secrets. Keep only short-lived, sanitized failure traces when needed.

Stage the checks as capabilities land. Foundation CI only requires existing build, health, lint, type and test targets. Never report a missing suite as passed. Docs-only changes can run a link check inside the same required job to avoid leaving a required check pending.

## Delivery and recovery

Use `.github/workflows/ci.yml` for PRs and reusable verification. Make `.github/workflows/deploy.yml` invocable only through `workflow_dispatch`. Require `refs/heads/main`, verify the exact event SHA in a clean job without production secrets, then recheck that SHA against current main before deploying. Abort a stale release. Pass only verified outputs from this run to the deployment job. Serialize production releases and do not cancel a running migration or deploy.

- Grant the scoped Cloudflare token and account ID only to trusted release steps. Keep OAuth credentials, Better Auth secret and Discord webhook in Worker secrets. Restrict the production environment to main where supported. A manual trigger alone is not a security boundary.
- Review pending D1 SQL. For the MVP, apply backward-compatible additions manually with Wrangler before code that depends on them. Block deployment while required migrations are pending. Separate destructive cleanup into a later release with a tested data recovery plan. Never apply remote changes during PR checks.
- Deploy the private demo Worker first on initial setup or compatible changes, then the public Worker with the exact verified web export. Ensure the public Worker still serves the custom domain and the demo has no public route. Do not enable another automatic deploy system in parallel.
- Check HTTPS, the public page, valid JSON from /api/health and /api/status, and anonymous 401 from /api/admin/monitors. Confirm a fresh scheduled sample after the next interval. Avoid triggering simulated outages against production in CI.
- On failure stop further releases, identify the failing Worker, restore its last known compatible version, then repeat checks. Worker rollback does not undo D1 changes. Keep schema and bindings compatible with the prior release. Record the incident and add a regression test.

Automatic production deployment is outside the approved workflow. A rollback rehearsal does not change the release policy.

## Cost controls

Use standard Linux runners. Public standard runner compute is free. GitHub Free private usage draws from included compute. Confirm remaining usage and disable paid overages before running CI. If quota is exhausted, continue local testing and defer releases until required CI is available. Keep logs short and omit routine artifacts. Use local Playwright for large browser matrices. No hosted AI reviewer, dedicated VPS or always-on staging is required.

References — [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), [branch protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), [workflow security](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions), [deployment environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments), [Cloudflare deployments](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/) and [Worker rollbacks](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/).
