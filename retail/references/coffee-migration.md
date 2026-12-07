# Coffee Migration

Migration tracking ticket: [HRTL-16634](https://genius.atlassian.net/browse/HRTL-16634). Plan against its children; execute from an individual child ticket, not the parent.

Read the [shared rules](coffee-migration/rules.md), then pick **one** entry point:

| Request                                                       | Start with                             | Output                                                                         |
| ------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------ |
| Analyze remaining Coffee, prioritize work, or revise a wave   | [Plan](coffee-migration/plan.md)       | Updated `<project>/.coffee-migration/plan.md`; no Jira or product code changes |
| Turn a plan item into a ticket, or reconcile an issued ticket | [Ticket](coffee-migration/ticket.md)   | Self-contained draft; publish or edit Jira only when requested                 |
| Migrate, verify, or independently review a Jira key           | [Migrate](coffee-migration/migrate.md) | Ticket-scoped changes and verification evidence; review-only makes no changes  |

**Plan and ticket workspace.** Use only this skill, the selected product checkout (`<project>`), Git/source search and Jira. Migration-specific scripts must come from this skill or be written directly in the active stage directory. For the main session and subagents, **all** intermediate files (including temporary scripts, drafts and handoff notes) stay under `<project>/.coffee-migration/.plan/` for planning or `<project>/.coffee-migration/.ticket/<item-id>/` for ticket work. For issued-ticket reviews use the Jira key if no plan ID is known. Never stage files elsewhere, write into the skill, or commit scratch files. The only other local output is `.coffee-migration/plan.md`: plan maintains it; ticket records confirmed issuance only. Migrate still follows its own verification instructions.

**Jira ownership (both stages).** Read all pages of `parent = HRTL-16634` across statuses. For non-draft `[Coffee]` children compare exact repo-relative paths from explicit `Target Files`, not mentions in supporting changes. Record the read time; missing lists or incomplete reads are gaps, not free scope.

**Keep three authorities separate.** The plan owns sequencing and rationale. The issued ticket owns the scope and acceptance conditions for one job. These references own reusable rules. Source code establishes what exists today; neither a plan entry nor a Jira status proves a change has landed. Execution never requires the plan, a past conversation, or a separately installed migration skill.
