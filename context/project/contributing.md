# Contributing

## Commit messages

Use Conventional Commits with a scope:

```text
<type>(<scope>): <description>

[optional body]
```

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `style`, `ai`. Scope is usually the repo name (e.g.
`winter-cli`, `winter-product`) or a subsystem within it.

When the optional local `winter-workflow` extension is installed, its `/wf-commit` skill can generate this format.
Without it, write the commit message directly.

### Issue references

When a commit completes a GitHub issue, include a `Closes #N` footer on its own line at the end of the message. GitHub
recognizes the keyword and auto-closes the issue once the commit lands on the default branch, and links the issue back
to the commit SHA on both sides.

```text
refactor(winter-cli): migrate WorkspaceHandler tables to render_table

[optional body]

Closes #2
```

Use `Closes #N` (or `Fixes #N` / `Resolves #N`) for issues this commit finishes. Use `Refs #N` to cross-link an issue
this commit relates to but doesn't close. Always use the short `#N` form, not the full issue URL — only the short form
triggers GitHub's auto-close and back-link behavior.

A bare `#N` always resolves against **the repo the commit lands in**, not the repo the issue was filed in. In this
workspace a fix often lands in a different repo than the one tracking it (e.g. a `winter-workflow` issue resolved in
`winter-context`), so before writing the footer, confirm which repo the issue lives in. When it isn't the commit's repo,
**scope the reference** with the `owner/repo#N` form — `Closes paul-gross/winter-workflow#21` to close it (cross-repo
auto-close works given push access to the target repo) or `Refs paul-gross/winter-workflow#21` to link without closing.
A bare `#21` there silently targets the commit's repo and leaves the real issue open.

## GitHub issues

Every `paul-gross/winter*` repo carries the canonical label set owned by `winter-github:/context/gh-cli.md` (§
Bootstrapping the canonical label set). `c5xlabs/winter-workspace` is the reference repo — when label drift is
suspected, diff against it. When creating a new winter-ecosystem repo on GitHub, bootstrap the full set before filing
its first issue.

## Publishing planning work

Planning work in `winter-planning` is published to the GitHub repo of the code project that builds it. Read that repo
from the project's `url` in `.winter/config.toml`. Don't guess it from the project name. The `workspace` planning
project is built in `winter-workspace`, and that repo is **`c5xlabs/winter-workspace`**. So its epics and slices are
published there and recorded as `external: github:c5xlabs/winter-workspace#N`. Records made before the repository moved
name `paul-gross/winter#N`; GitHub redirects them, so leave them as they are.

## Pre-commit checks

No automated gate (no PR review, no CI). Follow each project repo's own `CONTRIBUTING.md` and `context/` for its
pre-push checks. Shared testing governance is routed from `winter-context:/standards/index.md`.

## Delivery

- Default branch: `master` on every repo.
- No PR/MR flow and no feature branches — completed work is pushed directly to `origin/master`. Always rebase onto the
  latest `origin/master` first so history stays linear and each landed unit of work is a single commit (one feature or
  fix per commit, no merge commits).
- See `workspace:/context/winter/worktree-ops.md` for the exact git commands per worktree (sync, push, complete).

## Post-delivery

Nothing automated — no deploys, no tags, no changelog.
