# Shared migration rules

| Decision | Evidence to check |
| --- | --- |
| Who depends on this file? | Trace imports **in both directions**: `sr/…` aliases and relative paths, plus independent `Sagamore.*` registrations and consumers. Check relevant `require.context` patterns, preloads/cycles, dynamic keys, `JST` templates, view extensions, events, and route registry rows. Zero search hits do not prove dead code. |
| Convert directly or split? | Convert a cohesive single module directly. For multiple inline classes, map each class to its own file in the appropriate layer; also map shared helpers, closure state, and event edges. Extract dependencies before dependents and migrate the orchestrating shell last. Size affects ticket count, not the one-class-per-file rule. |
| What must stay compatible? | Check actual exporter **and** caller forms: bare `require`, `.default`, and named imports are not interchangeable. Preserve public globals, registration side effects and load order. Check CoffeeScript 1.x implicit returns, null checks, callback `this`, prototype initialization, Backbone `.extend`, and React mixin/autobinding semantics. Translate from source; never use a codemod or ship compiler output. |
| Which changes need extra proof? | Before converting the core App/Collection bases, verify subclasses use JS `.extend` and no Coffee importers remain; retain the constructor/extend contract and public globals. For entrypoints, compare loaded modules, aliases, and routes. The POS shell needs POS e2e and full manual checkout regression; payment, printer, and device checks use approved test environments. |

Record concrete source paths, callers, and observable behavior. Report dynamic or unverified behavior as unknown. Do not remove a global, delete code, or fix an unrelated legacy bug as a side effect of translation.
