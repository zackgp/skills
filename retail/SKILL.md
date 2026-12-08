---
name: retail
description: "Heartland Retail (springboard-retail) engineering workflows. Use to plan or adjust CoffeeScript migrations, draft Jira tickets from the plan, migrate and review code from a Jira ticket, or audit Snyk-listed GitHub branches and clean up confirmed selections."
---

# Retail

`springboard-retail` is the product repository. Its monolith frontend lives in `apps/monolith`; legacy Sagamore/Backbone code and React components coexist. Confirm the target checkout and follow its `AGENTS.md` before changing code.

Development runs in Docker Compose. Use the repository's `misc/dev-tools/bin/sr-dev` for product commands (`sr-dev test apps` for frontend Jest); the frontend service is `sr_web`. Do not run Yarn or Bundler on the host. A topic that mounts external tools specifies its own container wrapper.

Jira project: `HRTL`. Issue URLs use `https://genius.atlassian.net/browse/HRTL-XXXXX`, where `XXXXX` is the numeric issue number. Use this site for bare `HRTL-` keys.

## Topics

- [CoffeeScript migration](references/coffee-migration.md) — plan remaining work, issue a ticket, or execute/review one.
- [Snyk](references/snyk.md) — audit GitHub branches listed in Snyk and delete only confirmed selections.
