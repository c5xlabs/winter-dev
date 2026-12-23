# Project context — building winter, with winter

This workspace develops the **winter** platform, its planning and governance, and the service test fixture. The
authoritative project and standalone lists are in [`.winter/config.toml`](../.winter/config.toml); the
[README](../README.md) describes their roles.

Shared engineering governance comes from the `c5xlabs/winter-context` standalone at `.winter/ext/context`; its project
checkout is for development. `legacy-winter-context` is not an active governance provider. Planning governance comes
from the `winter-context-planning` standalone at `.winter/ext/context-planning`, and suite product planning is installed
from the `winter-planning` standalone at `.winter/ext/winter-planning`; both project checkouts are for development.
GitHub tooling is a standalone extension; service providers are built into the workspace CLI.

Personal extensions are declared in the gitignored `.winter/config.local.toml`. `winter-workflow` is optional, not a
shared workspace dependency.

## Working across repos

- **Follow the target repo's own rules.** Read its `AGENTS.md`, `CONTRIBUTING.md`, and `context/` where present before
  changing it, and land work the way it says. Where it states no landing rule, ask before pushing.
- **Scope issue references.** A bare `#N` in a commit resolves against the repo the commit lands in. When the issue
  lives in another repo, write `Closes owner/repo#N` or `Refs owner/repo#N`.
- **Publish planning work to the repo that builds it.** Work planned in `winter-planning` is published to the GitHub
  repo of the code project that builds it, read from that project's `url` in `.winter/config.toml`. The `workspace`
  planning project is built in `c5xlabs/winter-workspace`, so its epics and slices are recorded as
  `external: github:c5xlabs/winter-workspace#N`. Older records naming `paul-gross/winter#N` redirect; leave them.

## Running an environment

Provisioning and services need Docker with Compose v2, tmux, uv, Node with npm, and Rust with cargo on the host.
`winter workspace env export <env>` prints an environment's ports and URLs; `winter-test-service` serves its web app on
`WTS_WEB_PORT` and its API on `WTS_API_PORT`.

Start the services with `winter workspace service up <env> --wait`, which fails when the API or web app is not healthy
in time. The worker has no health check, so confirm that its log advances with
`winter workspace service logs <env>/worker`. Without `--wait`, a tmux service that exited at once still counts as
started. Running `up` again does not revive a stopped one; `winter workspace service restart <env>/<service>` does.
