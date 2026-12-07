# Coffee Migration

Migration tracking ticket: [HRTL-16634](https://genius.atlassian.net/browse/HRTL-16634). Plan against its children; execute from an individual child ticket, not the parent.

Read the [shared rules](coffee-migration/rules.md), then pick **one** entry point:

| Request                                                       | Start with                             | Output                                                                         |
| ------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------ |
| Analyze remaining Coffee, prioritize work, or revise a wave   | [Plan](coffee-migration/plan.md)       | Updated `<project>/.coffee-migration/plan.md`; no Jira or product code changes |
| Turn a plan item into a ticket, or reconcile an issued ticket | [Ticket](coffee-migration/ticket.md)   | Self-contained draft; publish or edit Jira only when requested                 |
| Migrate, verify, or independently review a Jira key           | [Migrate](coffee-migration/migrate.md) | Ticket-scoped changes and verification evidence; review-only makes no changes  |

**Keep three authorities separate.** The plan owns sequencing and rationale. The issued ticket owns the scope and acceptance conditions for one job. These references own reusable rules. Source code establishes what exists today; neither a plan entry nor a Jira status proves a change has landed. Execution never requires the plan, a past conversation, or a separately installed migration skill.
