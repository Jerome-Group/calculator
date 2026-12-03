# Calculator

Calculator is a public mathematical notebook with browser-local computation,
ChatGPT sign-in, and scoped D1 workspace sync.

## Poteto

Use `pstack:poteto-mode` for design, coding, refactoring, review, and verification.
Invoke `pstack:architect` for consequential interfaces and the Poteto bug-fix
playbook for hard regressions. Put recurring corrections in the code or a check.

Every GitHub branch, local branch, and worktree needs an owner and a current
purpose. Check them at task start and closeout. Confirm the intent of dirty or
untracked files. Commit intended changes, archive unfinished work, or clear
confirmed disposable output. After verifying delivery on protected main,
recover unique work and evidence and check job dependencies before removing
stale branches or worktrees. Record exceptions.

## Run and verify

Use Node 24 and the pnpm version in `package.json`. Run
`pnpm install --frozen-lockfile` and `pnpm dev`. Keep the engine asset pins,
Pyodide lock, and licences tracked.

Read [verify](.agents/skills/verify/SKILL.md) and load the relevant feature entry.
Run `pnpm --silent verify run --group core --json`. The browser journey has its
own evidence gate. Maintain the CLI, feature map, and source-bound formal
checks when changing their behavior. Use `pstack:maintain-verification-skill`
and `pstack:maintain-formal-verification-skill`.

Production identity comes from Sites authenticated headers. The loopback
preview identity is synthetic. Preserve the Sites `DB` binding and keep the
original archival history local. Keep working state and evidence on verified
external storage.

Open a pull request and keep the required product checks green. Keep
credentials out of Git. Read [SECURITY.md](SECURITY.md) for reporting.
