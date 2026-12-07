# Ticket: publish one executable unit

For a new ticket, start with a stable roadmap item; for a review, start with the issued key. Follow the [shared workspace and Jira ownership rules](../coffee-migration.md). Check targets, callers and prerequisites against `origin/staging`; distinguish local-only changes. Keep the scope check, draft or review together in the item's `.ticket/` directory. Stop on landed, conflicting or unverifiable scope instead of reissuing it; a review never creates or edits Jira.

Draft a concise English `[Coffee]` ticket under [HRTL-16634](https://genius.atlassian.net/browse/HRTL-16634), project `HRTL`, label `TeamRocket`. Use these fields:

- **Target Files:** `File | Action`, one exact product-repo-relative path per row. Distinguish `Convert to JavaScript` from `Delete`; deletion needs explicit approval and evidence that neither consumers nor load-time effects need the file. For a prerequisite, state **split only** or **tests only**, name the symbols/destinations or tests, and say what stays in Coffee.
- **Supporting changes** (if needed): name necessary caller, registry, test, or config edits and why. Include blockers, required landing order, and anything that must stay untouched. Supporting files are not additional conversion targets.
- **Scope:** state the verified route or call chain, behavior to preserve, and ticket-specific acceptance conditions, including any required manual or device checks. Do not paste the whole roadmap or generic rules.

**Handoff test:** hide the plan and scratch files. Given only the key and this skill, can a fresh session identify the targets, exclusions and how to verify them? Trace each proposed QA entry point to the changed code; a similarly named page is not evidence.

Default to a draft. On explicit authorization, verify the Jira parent/type, publish, and write the returned key and issuance status back to the same plan item. If the write outcome is unclear, look it up before retrying. Later plan edits do not change an issued ticket: propose the exact amendment or a follow-up ticket and obtain authorization before writing Jira.
