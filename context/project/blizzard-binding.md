# This workspace's Blizzard binding

Blizzard is the Winter Fleet that builds Winter. Read this before any call to it. Calls need an account on its tenant;
nothing else in this workspace does. General product usage belongs to
[blizzard-usage](../../.winter/ext/winter-fleet-usage/index.md); this page supplies the target and authority.

## Target and access

| Fact                 | Binding                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| Hub / board          | `https://blizzard.grosscode.net` — production, the real fleet, not a development or test hub                 |
| Tenant               | `paul-gross`, ID `ten_01M4N8ZW1AXGMFD9WCAFJ1FJZB`                                                            |
| Project              | `winter` — the project slug for this workspace; do not select `blizzard` for Winter work                     |
| Human authentication | GitHub OAuth through `winter hub login`; reads also require a session                                        |
| CLI                  | `winter hub` and `winter runner`, matching the hub in major version, and in minor version while major is `0` |

Use these shell bindings with the examples in `blizzard-usage`:

```bash
export HUB_URL=https://blizzard.grosscode.net
export TENANT=ten_01M4N8ZW1AXGMFD9WCAFJ1FJZB
export PROJECT=winter
```

Pass the tenant and hub explicitly on tenant-scoped calls, and the project on project-scoped calls. Confirm the project
before a mutation:

```bash
winter hub project get "$PROJECT" --tenant "$TENANT" --hub-url "$HUB_URL"
```

The project slug is the recorded selector here; take its stable `project_id` from that read when an interface requires
an ID. Do not invent one or reuse the Blizzard project's identity. Credentials and session tokens stay outside this
repository. Follow the [usage connection guidance](../../.winter/ext/winter-fleet-usage/context/connection.md) for
sign-in and access problems; a source or feature checkout is not an approved installed CLI.

## Authority and machine ownership

An interactive assistant acts for the operator within the user's request. It is not a fleet worker without an assigned
lease and injected worker interface. Read access does not authorize ingestion, promotion, answers, merges, or other
mutations beyond the task.

Blizzard's runners work on two hosts, `xps` and `amd-9950x`. Operating either one, its runner service, or its workspace
checkouts needs the operator's explicit request, even from a session on that machine. Access to the hub does not grant
runner-host access.

Adding a repository to Winter's local configuration does not register it with the fleet. Do not create hub repository,
source, or project links as a side effect of workspace setup. Follow the
[cross-repo rules](./index.md#working-across-repos) when preparing or delivering Winter work; a landing does not
authorize a fleet deployment.

## Operator workflows

Use the [shared operator workflows](blizzard-usage:/context/workflows/index.md) for marshalling, tending the garden, or
reviewing proposals. Gardening uses Winter's own scope ground and criteria registry, not Blizzard-development criteria;
resolve those from the selected routine and target's context before recommending runs.

For a request to marshal Winter's backlog, use the
[shared marshalling workflow](blizzard-usage:/context/workflows/marshalling.md) with this binding. Establish the
intended backlog sources, any manual-only or release-gated work, priority, and approval checkpoints with the operator
when the request leaves them unspecified. Do not import Blizzard-development labels or selection policy into Winter.
