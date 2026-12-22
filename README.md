# winter-dev

The C5X Labs meta workspace: a winter workspace for developing winter itself.

Project repositories are developed in coordinated feature environments; standalone extensions supply the workspace's
installed tooling and governance. It's the dogfooding setup — winter, used to build winter.

> **Note:** while this is technically eating our own dogfood, please do not eat yellow snow.

## Project repos

Declared in `.winter/config.toml` and managed by `winter workspace setup`:

- **[winter](https://github.com/c5xlabs/winter)** — the platform launcher repo
- **[winter-planning](https://github.com/c5xlabs/winter-planning)** — suite product planning
- **[winter-context](https://github.com/c5xlabs/winter-context)** — shared engineering governance
- **[winter-context-planning](https://github.com/c5xlabs/winter-context-planning)** — product and engineering planning
  governance
- **[winter-test-service](https://github.com/c5xlabs/winter-test-service)** — full-stack service fixture
- **[winter-nvim](https://github.com/c5xlabs/winter-nvim)** — Neovim integration for winter workspaces
- **[winter-docs](https://github.com/paul-gross/winter-docs)** — documentation site for the Winter framework
- **[winter-workspace](https://github.com/c5xlabs/winter-workspace)** — the workspace framework (Rust CLI)
- **[legacy-winter-context](https://github.com/paul-gross/winter-context)** — legacy Python conventions, exemplars,
  README guide; retained for development, not installed as governance

The names above are local checkout names. GitHub repositories and the installed `winter` command keep their own
identities. Project source checkouts live in `projects/<name>/`; development happens in `<env>/<name>/` worktrees.

## Installed extensions

Standalone repos in `.winter/config.toml` are installed once under `.winter/ext/`, not worktreed per feature:

- **[winter-canon](https://github.com/c5xlabs/winter-canon)** — universal harness conventions
- **[winter-context](https://github.com/c5xlabs/winter-context)** — shared engineering governance
- **[winter-planning](https://github.com/c5xlabs/winter-planning)** — suite product planning
- **[winter-context-planning](https://github.com/c5xlabs/winter-context-planning)** — product and engineering planning
  governance
- **[winter-github](https://github.com/c5xlabs/winter-github)** — GitHub issue tooling
- **[winter-fleet-usage](https://github.com/c5xlabs/winter-fleet-usage)** — guidance for using Blizzard from this
  workspace

The Docker and tmux service providers are built into the workspace CLI.

`winter-context`, `winter-planning`, and `winter-context-planning` are both development projects and installed
standalones; their installed copies are updated independently of feature worktrees.

Personal extensions, and projects not everyone can access, belong in the gitignored `.winter/config.local.toml`. For
example, to use [winter-workflow](https://github.com/paul-gross/winter-workflow) locally, add:

```toml
[[standalone_repository]]
name = "winter-workflow"
url = "git@github.com:paul-gross/winter-workflow.git"
path = ".winter/ext/workflow"
```

Run `winter workspace setup` after changing the repository declarations. Workflow-specific agent model overrides also
belong in the local config. The shared workspace does not require winter-workflow.

## Getting started

1. Clone this repo.
2. Install the [winter CLI](https://github.com/c5xlabs/winter#-installation), then run `winter install` for the
   Workspace version pinned in `.winter/config.toml`, and `winter workspace setup` to clone projects and standalone
   extensions.
3. Run `winter workspace env create alpha`, then `winter workspace provision alpha` before running services or
   exercising the environment.
4. Work in `alpha/`. Each project repo is a worktree on branch `alpha`.

See `AGENTS.md` and `context/project.md` for workspace conventions.

## What this is *not*

This repo isn't the winter framework; it only configures a workspace for developing it. The workspace CLI is a released
binary, so a CLI change in a feature worktree is exercised by building it there, not through `winter workspace`. The
final Python version is kept as the `python-cli` branch of
[`c5xlabs/winter-workspace`](https://github.com/c5xlabs/winter-workspace).

It replaces `paul-gross/winter-workspace`, which is left as is. The two can sit side by side: this one uses service
prefix `wdv` and ports from 6000.

## License

Source-available under the Functional Source License 1.1 (FSL-1.1-ALv2). Each release converts to Apache License 2.0 two
years after it ships. See LICENSE.
