# Calculator

Calculator is a public mathematical notebook. Calculations run in the browser.
ChatGPT Sites supplies authenticated identity and D1 stores scoped workspaces.

## Start here

Use `pstack:poteto-mode` for engineering. Inspect the branch, worktrees, open
PRs and working tree. Name an owner and current purpose for each branch and
worktree you use. Confirm the intent of dirty or untracked files before
committing, archiving, or removing them. At closeout, check delivery against
protected main and remove stale branches and worktrees only after recovering
unique work and evidence and checking running dependencies. Record exceptions.
Keep work, temporary state, caches and evidence on verified external storage.

| When                                                | Start here                                                                                                                                                                                                    |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A consequential interface or state boundary changes | Invoke `pstack:architect`. Ask how users enter, leave and recover before choosing the API.                                                                                                                    |
| A regression is hard to explain                     | Run the Poteto bug-fix playbook. Reproduce through a normal entry point, test the cause, then add a failure detector.                                                                                         |
| A journey is new or changes                         | Load [verify](.agents/skills/verify/SKILL.md) and one [feature entry](.agents/skills/verify/features/README.md). Invoke `pstack:create-verification-skill` or `pstack:maintain-verification-skill` as needed. |
| A subsystem lacks a model or changes behavior       | Invoke `pstack:create-formal-verification-skill` or `pstack:maintain-formal-verification-skill`. Run `pstack:statechart` and compare the chart to the real journey.                                           |

## Put rules in code

Make the safe behavior the easy API call. Give each state one owner and use
names, directories and interfaces that show which code runs in the browser,
worker or server. Enforce important boundaries with types, lint, tests or
guarded interfaces. When a correction repeats, make the mistake impossible
or add a deterministic check with an actionable failure message. Remove old
examples another agent could copy. Fix the cause of a workaround before it
becomes a pattern. Keep prose for intent, operating instructions and decisions
that still require judgment.

## Verify each subsystem

Every subsystem must have a dedicated formal verification skill and a runnable,
source-bound statechart. Link both from its feature entry alongside the normal
CLI route and real verification journey. Use the [feature index](.agents/skills/verify/features/README.md)
to inventory subsystem owners. Fill a missing link or tool for an affected
subsystem before landing its behavior change. Update the source binding,
driver, feature entry, chart and journey together.

Name the invariants, failure and recovery transitions, assumptions and bounds.
Require a deliberately broken variant to fail for the expected property. Replay
counterexamples through the real entry point. For workspace preservation run
the [workspace skill](.agents/skills/workspace-preservation/SKILL.md), including
its normal and mutation runs. Use a proof for an algorithm when it answers a
property the statechart cannot. Use generated interaction sequences when order
or recovery matters. Compare user-visible chart transitions with recorded
behavior. Keep model, fixture and runtime conclusions separate.

## Run and verify

Use Node 24 and the pinned pnpm in `package.json`. Run
`pnpm install --frozen-lockfile` and `pnpm dev` for development. Keep the engine
asset pins, Pyodide lock and licences tracked. In the isolated checkout:

1. Run `pnpm --silent verify show <owner> --json` for the journey's source, fixtures
   and scenarios.
2. Run `pnpm --silent verify run --group core --evidence-dir "$CALCULATOR_QA_EVIDENCE/core" --json`.
   Set `CALCULATOR_QA_EVIDENCE` to a fresh absolute directory on verified external
   storage. A focused verifier run is useful while iterating.
3. If the change affects behavior in the browser, drive the built product through
   visible controls. Use the launch and doctor steps in the verify skill. Retain
   the trigger, observed result, relevant screenshots or traces, and a check of
   side effects. Validate the browser evidence before claiming release coverage.

Production identity comes from Sites authenticated headers. The local browser
journey uses synthetic identity. Preserve the Sites `DB` binding and original
archival history. Keep credentials out of Git and follow [SECURITY.md](SECURITY.md).

## Land and check the result

Open a small PR with the reason, observable result and evidence from its head.
Keep `checks` required and use automatic squash merge once the intended checks
are in place. If the base or head changes, reverify the resulting tree. Confirm
protected-main readback. For a release, observe the actual deployed behavior.
Run release smoke checks through the user's normal path. Automate bounded
discovery and repair only after the same single-change loop detects failures
reliably. Compare user outcomes and regressions alongside delivery speed, and
record verification cost when you can measure it.
