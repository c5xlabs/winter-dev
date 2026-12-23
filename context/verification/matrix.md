# Verifying winter-dev

These methods verify the workspace configuration itself. Each project in it declares its own.

## Commands

Run from the repository root.

| Method                       | Command                         |
| ---------------------------- | ------------------------------- |
| `winter-dev:markdown-format` | `npx --yes dprint@0.55.2 check` |
| `winter-dev:markdown-lint`   | `uvx rumdl@0.2.54 check .`      |

[CI](../../.github/workflows/ci.yml) runs both on every push and pull request. Change a tool version in both files.
Formatting is applied with `npx --yes dprint@0.55.2 fmt`.

## Manual testing

### Workspace configuration (`winter-dev:manual-config`)

Owed after changing `.winter/`, in a checkout that holds the change.

- Repositories, extensions, and managed content: run `winter workspace setup`, then `winter workspace doctor`. A pass
  completes both without a failure the change introduced.
- Provisioning, ports, and services: also create a `tool:scratch-env`, provision it, and start its services. A pass
  shows each changed service answering on its own port, or its log advancing; `service up` can report success for a
  service that did not start, as [the project context](../project/index.md#running-an-environment) explains.

**Gap**: CI does not load the configuration, so nothing automated catches a mistake in it.

## Tools

`tool:scratch-env` — `winter workspace env create <env>` makes a disposable feature environment to try a change in;
`winter workspace env destroy <env>` removes it.
