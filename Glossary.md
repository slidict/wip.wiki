# Glossary

### primary container

The one container `wip` treats as "the app": the target of `exec`, `run`, `build`, `shell`, and
every [interaction](Interactions). Named by `container:` under [Container Mode](Container-Mode),
and by `compose.service` under [Compose Mode](Compose-Mode) /
[Compose Native Mode](Compose-Native-Mode). It has no default — see [Dependencies](Dependencies).

### sidecar / dependency

Every other entry under `dependencies:` (or every other `compose.yml` service): a database, Redis,
a queue worker. wip only ever starts and stops these; it never execs into them. See
[Dependencies](Dependencies).

### interaction

A named project command declared in `wip.yml`, run as `wip <name> [args...]` — `wip rspec`,
`wip rails console`. Spelled `interaction:` (the primary key, same as `dip`) or `commands:` (an
alias). Declaring both is an error. See [Interactions](Interactions).

### dispatch

The built-in that runs an interaction explicitly: `wip dispatch NAME`. Needed only when an
interaction's name collides with a built-in command, since the built-in wins. See
[wip dispatch](wip-dispatch).

### bind mount

A host directory shared into the container (`.:/app`). Under WSLC this always crosses a virtiofs
boundary, which is what makes framework boot slow. See [Fixing a Slow Boot](Fixing-a-Slow-Boot).

### sync volume

The named volume that holds a mirror of your source, so the running app reads from fast storage
inside the VM instead of a bind mount. Defaults to `<container>-src`. See
[Source Sync](Source-Sync).

### mirror

One `rsync` pass from the read-only source mount into the sync volume. Run before boot by
`wip up`, on demand by `wip sync`, and repeatedly by `wip sync --watch`. One-way, host → volume.

### build-context cache

A persistent, incrementally updated copy of a WSL-side build context under
`%LOCALAPPDATA%\wip\contexts`, so `wslc build` reads a Windows-side directory. Automatic; there
is nothing to configure. (v1 called this the shadow context and made it opt-in.) See
[Build Context Caching](Shadow-Build-Context).

### staged context

The temporary directory `wip build` assembles by applying `.dockerignore` to the build context
before handing it to `wslc build`, for a context on a Windows drive. Distinct from the
build-context cache, which is persistent and used for a WSL-side context. See
[Dockerignore](Dockerignore).

### `WslcContainerState`

The integer `wslc list --format json` reports in each entry's `State` field:

| Value | State | Meaning for wip |
|---|---|---|
| `0` | invalid | not a usable container |
| `1` | created | exists, never started |
| `2` | running | up |
| `3` | exited | the only state `wip up --watch` restarts |
| `4` | deleted | gone; needs `wip up` to recreate, not `start` |

Unlike Docker there is no separate `dead` state. Reference:
[wsl.dev](https://wsl.dev/api-reference/c/enumerations/wslccontainerstate/). See
[Restart Policies](Restart-Policies).

### compose-for-wslc tool

A third-party binary that speaks Compose vocabulary against `wslc`. `mode: compose` bridges to one
of these; wip doesn't bundle or favor any. See [Third Party Compose Tools](Third-Party-Compose-Tools).

### `ConfigException`

The error type for invalid configuration or command options. A check can run at load time or
when a command uses the setting.
Catalog: [Configuration Errors](Configuration-Errors).

### declared volume

A named storage entry under `volumes:` in `wip.yml` with an explicit `persistent` boolean and a
canonical Linux `mount` path. Managed by [`wip volume`](wip-volume) and mounted into
[sandboxes](Sandboxes), independent of the app stack's `wip up`/`down` lifecycle.

### internal network

A sandbox network declared under `networks:` with `internal: true`, created with WSLC `--internal`
and an ownership label. Sandboxes on the same internal network can reach each other, while external
IPv4, public DNS, and other networks are blocked. See [Sandboxes](Sandboxes#networks).

### `resource_namespace`

The stable identifier in `wip.yml` (matching `[a-z][a-z0-9_-]{0,62}`) used to derive backend names
and ownership labels for declared `volumes:`, `networks:`, and `sandboxes:`. Required once any of
those three blocks has an entry. See [Sandboxes](Sandboxes#resource_namespace).

### sandbox

A long-lived, ownership-checked container declared under `sandboxes:` in `wip.yml`, separate from
the app stack (`dependencies:`/`compose:`). Managed by [`wip sandbox`](wip-sandbox) with its own
image, optional `command:`/`entrypoint:`, declared volumes, internal network, and optional
`report_relay:`. See [Sandboxes](Sandboxes).
