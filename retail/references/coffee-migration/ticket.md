# Ticket: publish one executable unit

Start with a stable item from `<project>/.coffee-migration/plan.md`. Recheck its files, callers, and prerequisites on current `origin/staging`; look up its recorded Jira key and check live `Target Files` ownership before issuing. If it has landed, overlaps another ticket, or has changed materially, report the difference instead of creating a duplicate.

Draft a concise English `[Coffee]` ticket under [HRTL-16634](https://genius.atlassian.net/browse/HRTL-16634), project `HRTL`, label `TeamRocket`. Use these fields:

- **Target Files:** `File | Action`, one exact product-repo-relative path per row. Distinguish `Convert to JavaScript` from `Delete`; deletion needs explicit approval and evidence that neither consumers nor load-time effects need the file. For a prerequisite, state **split only** or **tests only**, name the symbols/destinations or tests, and say what stays in Coffee.
- **Supporting changes** (if needed): name necessary caller, registry, test, or config edits and why. Include blockers, required landing order, and anything that must stay untouched. Supporting files are not additional conversion targets.
- **Scope:** state the verified route or call chain, behavior to preserve, and ticket-specific acceptance conditions, including any required manual or device checks. Do not paste the whole roadmap or generic rules.

**Handoff test:** hide the plan. Can a fresh session given only the key and these references tell what to change, what not to change, and how to verify it? For example, “follow the POS plan” fails; naming the views, their destinations, the route registration that stays unchanged, and the behavior to exercise passes.

Default to a draft. On explicit authorization, verify the Jira parent/type, publish, and write the returned key and issuance status back to the same plan item. If the write outcome is unclear, look it up before retrying. Later plan edits do not change an issued ticket: propose the exact amendment or a follow-up ticket and obtain authorization before writing Jira.
