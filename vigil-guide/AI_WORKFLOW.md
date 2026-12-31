# Vigil | AI coding workflow

**Approved Hybrid AI Workflow.** Use one task per session and review one focused diff at a time. Use your existing assistant within its available allowance. The repository and CI should work without a paid model or API key.

| Mode | Best fit | Trade-off |
|---|---|---|
| Mentor | First experience with D1, OAuth or Cron | You write the code after a short explanation. More practice, slower progress. |
| Task-driven implementation | Routine features with concrete acceptance criteria | AI writes and verifies a small change. You review the diff and explain it back. Requires precise task boundaries. |
| Test-first with separate review | Auth, authorization, migrations, incident transitions and bug fixes | Define failure cases first. Review in a fresh context after implementation. Higher effort and AI usage, stronger evidence for risky changes. |

## Session loop

1. Choose one task. Record scope, exclusions, evidence expected and a rollback plan if persistent data changes. Read only relevant design files.
2. Inspect the repository and local changes. For implementation, verify the work branch starts from updated dev and targets dev. After merge, sync dev before the next task. See [change path](GIT_CICD.md#change-path). State a short approach and assumptions. Ask only about a material product decision or missing authority.
3. Build the smallest end-to-end slice. For a defect, reproduce it first. For a risky change, verify a failing test before the fix.
4. Run focused checks then applicable workspace checks. Read the diff for accidental changes, secrets, new dependencies and contract drift.
5. Summarize evidence and skipped checks. Before accepting the change, explain the data flow, one failure mode and why the chosen solution fits the budget. Keep Git publication and production release under human control unless separately authorized.
6. Update a single task record with status and next step. Follow the root [AGENTS.md](../AGENTS.md). Use this guide for reference. Avoid duplicate progress files.

## Mode selection

Use PLAN for scope and trade-offs, MENTOR for guided practice, IMPLEMENT for pair programming, and REVIEW for a read-only diff review. In IMPLEMENT, apply test-first development to the high-risk cases in [TESTING.md](TESTING.md). The human operator reviews changes and initiates releases. AI review supplements that review.

Use [TASKS.md](TASKS.md) as the delivery record. Start with SOP-001.1 only when implementation is requested. Use [ROADMAP.md](ROADMAP.md) for milestone order. Put the task ID in the issue body and PR description. Follow the [Git conventions](GIT_CICD.md#git-conventions) for branch names and titles. Keep evidence and status in TASKS and link the PR instead of copying its discussion.

## Reusable prompts

**Mentor**

> Explain the selected task in Vietnamese with one example from this repository. Give me one small implementation exercise and its acceptance test. Let me write the solution before reviewing it.

**Review only**

> Review the current diff against the task and relevant design docs. Do not edit files. Prioritize reproducible correctness, authorization, migration, cost and regression issues. For each finding give file, line, impact and a test. Distinguish uncovered risks from confirmed defects.

**Handoff**

> Summarize the verified state, failing or skipped checks, decisions, local changes and the next smallest step. Update only the current task record. Do not include secrets or raw production data.

See [Master prompt](MASTER_PROMPT.md) for implementation mode and [Git and delivery](GIT_CICD.md) for release policy.
