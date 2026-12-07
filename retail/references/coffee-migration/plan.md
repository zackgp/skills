# Plan: maintain the migration roadmap

Create or update `<project>/.coffee-migration/plan.md`, the only roadmap. `<project>` is the root of the `springboard-retail` checkout selected for this session. Use it as-is on any branch; do not switch branches or worktrees to find a prior plan.

## File-backed planning and resumption

Follow the [shared workspace and Jira ownership rules](../coffee-migration.md).

Once the baseline is known, publish the waves, blockers, acceptance gates and next action in `plan.md`. The main session owns it and `.plan/README.md` (baseline, artifact paths, status, gaps, next steps). Give each subagent a disjoint scope and a unique `.plan/` output path; checkpoint incrementally and return only a summary and path. On resume, read the roadmap and index first, recheck source and Jira, and reconcile counts before marking work complete.

Preserve others’ notes. Do not store secrets, change product code or write Jira.

## Planning decisions

1. **Analyze the current state first.** Inventory remaining `.coffee` files and trace dependencies in the working tree, including relevant uncommitted changes. Record HEAD and distinguish local work from changes confirmed on `origin/staging`. Compare the working-tree inventory (including untracked sources, excluding deleted files) with `git ls-tree -r --name-only origin/staging` and the live Jira target lists before proposing unclaimed work.
2. **Choose units of work.** Apply the shared rules to candidate files. Group by behavior and dependency direction; separate a shared prerequisite from its consumers. Use closed tickets and linked commits/PRs to explain past decisions, checking the landed code before reusing a precedent.
3. **Record each decision.** Give each item a stable ID, target paths and actions, prerequisites, proposed order and reason, acceptance focus, and Jira key/status if issued. For a split, include the symbol-to-path map and a separately shippable order; keep the shell runnable between steps. Link these details from the roadmap.
4. **Create or reconcile.** No prior plan is required. If this checkout contains earlier plans or reports, use them for context, not as the current inventory. On update, preserve stable IDs and still-valid decisions; explain what was added, landed, reassigned, or remains blocked. Send changes to issued scope through the ticket workflow.
