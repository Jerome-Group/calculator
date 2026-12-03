# Runtime and state ownership

Use [the feature journeys](../.agents/skills/verify/features/README.md) to find a
user path and its checks. This guide explains the runtime boundaries that those
journeys share.

## Identity and cloud saves

The Worker serves the app and authorizes account-scoped cloud saves through
[the workspace route](../app/api/workspace/route.ts). Sites supplies authenticated
request headers and the logical D1 binding `DB`. Keep that binding when publishing.
A new Sites registration does not transfer records from an existing database.

A workspace contains one account's notebooks and settings. A notebook contains
definitions, History snapshots and graphs. Definitions are named reusable
mathematical objects. D1 revisions guard writes against stale snapshots.
[Workspace sync](../lib/calculator/sync.ts) uses account generations to make
asynchronous work from prior accounts inert. A browser writer keeps its dirty
snapshot durable until cloud acknowledgement covers the same saved state.
Divergence may preserve a notebook as an offline copy. Recovery follows the
original owned version rather than comparing rendered names or equations.

The loopback preview supplies synthetic identity. Use it for local integration
journeys. Live Sites sign-in requires a separate browser observation. Read the
[workspace preservation skill](../.agents/skills/workspace-preservation/SKILL.md)
for the normal, recovery and mutation checks.

## Computation and offline assets

The browser worker evaluates mathematics locally. [Engine preparation](../scripts/prepare-engine.mjs)
verifies the reviewed package, wheel and build inputs before publishing assets.
The [engine manifest](../scripts/engine-assets.json) owns source pins and hashes.
Keep the lock, checked-in source and notices in Git. Build artifacts remain
generated. A cold preparation may need network access.

The worker accepts calculation only after the captured build reports Ready.
Prepared offline use requires a complete matching asset set and the signed-in
shell. Incomplete preparations do not replace usable sets. The
[service worker](../public/sw.js) owns internal cache selection and sign-out
revocation. Verify preparation, interruption, retry and sign-out through the
[offline journey](../.agents/skills/verify/features/offline-reference.md).
Retain exact expression and percentage semantics across parser and patch changes.

## Results and transient controls

History owns calculation results. The plan for an investigation can be edited.
A run freezes its cases, questions, settings and source objects. A run, case,
and step address identifies an ordinary History entry. Case previews, numeric
evidence, and graph selections are transient projections. An original-run
backup includes its inputs and saved History entries. The
[investigations journey](../.agents/skills/verify/features/investigations.md)
checks the plan, run and evidence together.

Inline Graph analysis refers to the saved History entry. Changing the inputs
or leaving Graphs clears that selection. Late completions cannot replace a
newer request or move focus. Keep the editor's exact grouping, numeric
literals, focus and keyboard behavior in the
[calculation](../.agents/skills/verify/features/calculation.md) and
[graphs](../.agents/skills/verify/features/graphs.md) journeys.
