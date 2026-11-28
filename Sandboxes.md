# Sandboxes

An additive, optional part of `wip.yml`: **named sandboxes** are long-lived containers declared
beside your app's stack, each with its own image and its own declared storage. They are what
[`wip sandbox`](wip-sandbox) operates on.

Nothing here changes the stack. `dependencies:`, `compose:` and `sync:` keep working exactly as
they did, and `wip up` / `down` / `exec` / `sync` never touch a sandbox. Declaring resources is
also inert on its own: **loading `wip.yml` — or running `wip config` — never creates, mounts or
deletes anything.** Only [`wip sandbox`](wip-sandbox) and [`wip volume`](wip-volume) do that.

```yaml
version: 1
resource_namespace: example-project

volumes:
  - name: project
    persistent: true
    mount: /workspace
  - name: scratch
    persistent: false
    mount: /tmp/work

sandboxes:
  - name: first
    image: example/tool:1
    volumes: [project, scratch]
  - name: second
    image: example/tool:1
    volumes: [project]
```

## `resource_namespace`

One explicit, stable identity for everything this `wip.yml` declares. It is **required as soon as
`volumes:`, `networks:`, or `sandboxes:` has an entry**, and it must match `[a-z][a-z0-9_-]{0,62}`.

Backend names are derived from it, so changing it designates **different** resources rather than
renaming the existing ones. Keep the old value around if you still have resources to clean up.

## `volumes:`

A sequence — not a mapping — so duplicate names are rejected instead of silently overwriting each
other:

| Key | Required | Contract |
|---|---|---|
| `name` | yes | Matches `[a-z][a-z0-9_-]{0,62}`, unique within volumes |
| `persistent` | yes | A real YAML boolean. **There is no default** |
| `mount` | yes | Canonical absolute Linux path: no control characters, no empty segments, no `.` or `..`, no trailing slash (except `/` itself), no commas |
| `sync` | no | A host directory this volume is mirrored from. See [below](#mirroring-a-host-directory-into-a-volume) |

`persistent` has to be written out because the two values mean opposite things for your data, and
defaulting would mean guessing in the destructive direction:

- `persistent: true` — kept when a sandbox is destroyed, and reused by the next `create`.
- `persistent: false` — ephemeral. Retained while any container, including a stopped one,
  references it. After recorded use and removal of the last reference, reconciliation removes it;
  unused volumes and unknown states are retained. After cleanup, the next `create` gets fresh storage.

Sandbox destruction runs reconciliation. Removing a container directly through the backend does
not run it automatically.

## `networks:`

An optional sequence of isolated networks that sandboxes can attach to:

```yaml
networks:
  - name: scan
    internal: true
```

| Key | Required | Contract |
|---|---|---|
| `name` | yes | Matches `[a-z][a-z0-9_-]{0,62}`, unique within `networks:` |
| `internal` | yes | A real YAML boolean. **There is no default** |

A sandbox may only reference a network declared `internal: true`. Referencing a network declared
`internal: false` or an undeclared network is rejected at load time, so a key that looks like an
isolation boundary can never silently grant unrestricted egress.

How the boundary works:

- **WSLC `--internal` and ownership labels.** Creation runs `wslc network create --internal` with an
  `io.slidict.wip.owner` label and a backend name hashed from `resource_namespace` (`wip-n-...`).
  The boundary lives outside the container, so processes inside the sandbox cannot lift it.
- **Fail-closed verification.** `wip sandbox create`, `exec`, and `attach` verify that the declared
  network exists, belongs to wip, and has `Internal: true` before starting or entering the
  container. Any verification failure stops the operation rather than falling back to the default
  bridge.
- **Shared teardown.** Two sandboxes on the same declared network can reach each other; sandboxes on
  different declared networks cannot. `wip sandbox destroy` removes the network once no containers
  (including stopped ones) remain attached — destroying one sandbox while another is still attached
  leaves the network standing.
- **IPv4 only.** WSLC networking is IPv4-only (`EnableIPv6` stays false and containers receive no
  IPv6 address even if an IPv6 subnet is declared), so IPv6 isolation is out of scope until WSLC
  supports IPv6. See
  [docs/sandbox-network-isolation.md](https://github.com/slidict/wip/blob/main/docs/sandbox-network-isolation.md).

## `sandboxes:`

Also a sequence, also with unique names:

| Key | Required | Contract |
|---|---|---|
| `name` | yes | Matches `[a-z][a-z0-9_-]{0,62}`, unique within sandboxes |
| `image` | yes | Nonempty, no control characters, must not start with `-`. **Its main process must keep running** (via image `CMD` or declared `command:`/`entrypoint:`) — a container that exits at once is a failed creation |
| `volumes` | no | Names of volumes declared above. Omitted means no mounts |
| `network` | no | Name of an `internal: true` network declared in `networks:`. Replaces the backend's default network; omitted keeps the backend default |
| `command` | no | Non-empty sequence of non-empty strings appended after the image reference without shell parsing. Omitted keeps the image's `CMD` |
| `entrypoint` | no | Non-empty executable string without whitespace, control characters, or a leading `-`. **Requires `command:`** |
| `report_relay` | no | Explicit YAML boolean (`true` or `false`, default `false`). Opts the sandbox into host-side Herdr status reporting via `wip sandbox relay` |

There is no notion of a sandbox's role or purpose. wip infers nothing from a name, and
`agent`/`purpose`/`mode`-style keys are rejected rather than ignored.

### Overriding `command` and `entrypoint`

Use `command:` when an image's default `CMD` exits immediately (for example, `bash`) or when you
want a specific keepalive process:

```yaml
sandboxes:
  - name: scanner
    image: example/tool:1
    command: [sleep, infinity]
  - name: nuclei
    image: example/nuclei:1
    entrypoint: sleep
    command: [infinity]
```

- `command:` is passed as raw argv without shell splitting. Split flags into separate elements
  (e.g. `[nginx, -g, 'daemon off;']`); the first element must not contain whitespace. Quote numbers
  and booleans (e.g. `[sleep, '600']`), because unquoted YAML scalars load as non-strings and are
  rejected.
- `entrypoint:` overrides only the executable (`--entrypoint`), which also clears the image's `CMD`.
  Because the executable would otherwise run with no operands, `wip sandbox create` refuses an
  `entrypoint:` unless `command:` is also set.
- Changing `command:` or `entrypoint:` on an existing sandbox requires `wip sandbox destroy` and
  `wip sandbox create` — see [Changing an existing sandbox](#changing-an-existing-sandbox).

### Isolating a sandbox on an internal network

Declare an `internal: true` network and point each sandbox's `network:` at it:

```yaml
networks:
  - name: scan
    internal: true

sandboxes:
  - name: target
    image: example/app:1
    network: scan
  - name: scanner
    image: example/tool:1
    network: scan
    command: [sleep, infinity]
```

`target` and `scanner` can reach each other on `scan`, while external IPv4, public DNS resolvers,
and other networks are blocked. Omitting `network:` leaves the sandbox on whatever default network
the backend attaches.

### Report relay (`report_relay`)

Set `report_relay: true` on a sandbox when an agent CLI inside it should report status (`idle`,
`working`, `blocked`, `unknown`) back to Herdr on the host without exposing Herdr's pipe inside the
sandbox:

```yaml
sandboxes:
  - name: agent
    image: example/agent:1
    report_relay: true
```

Run `wip sandbox relay agent` on the host from the target Herdr pane. Every `wip sandbox exec` into
a `report_relay: true` sandbox exports:

- `WIP_REPORT_FIFO=/run/wip/report.fifo` — the mode-0600 FIFO the host relay creates and reads
- `WIP_REPORT_SOURCE=wip:<name>` — the sandbox's source identifier
- `HERDR_PANE_ID` — passed through from the host when set and free of control characters

The host relay forwards only `pane.report_agent` and `pane.report_agent_session` JSON lines (up to
16 KiB), refuses any line supplying `pane_id`, and stamps `pane_id` and `source` itself. See
[wip sandbox](wip-sandbox#relaying-agent-reports) and
[docs/herdr-agent-status-reporting.md](https://github.com/slidict/wip/blob/main/docs/herdr-agent-status-reporting.md).

### Sharing and isolation fall out of the references

Mount the same volume in two sandboxes and they share that storage. Only sandboxes referencing
a volume are given that mount by wip. In the example below, "cannot see scratch" describes the
mounts wip provides; host administrators and other backend clients may still access the storage:

```yaml
sandboxes:
  - name: first
    image: example/tool:1
    volumes: [project, scratch]   # shares both
  - name: second
    image: example/tool:1
    volumes: [project]            # shares project, cannot see scratch
```

### What is rejected at load

Catching these when the file is read is the point of the sequence-with-explicit-names shape:

- a duplicate volume, network, or sandbox name
- a sandbox referencing a volume or network that isn't declared, referencing a non-internal network (`internal: false`), or referencing the same volume twice
- two volumes mounted at the same path **inside one sandbox** (the same path in *different*
  sandboxes is fine)
- unsupported keys in a volume, network, or sandbox entry
- a missing `resource_namespace` when `volumes:`, `networks:`, or `sandboxes:` is declared
- a `sync.mount` overlapping the volume's own `mount`, or a `sync` without an `image`
- a non-boolean `persistent`, `internal`, `delete`, or `report_relay`, or an invalid `command`/`entrypoint` shape

A volume targeting `/` and a sandbox declaring `entrypoint:` without `command:` are accepted at
load time, but refused by `wip sandbox create`.

Nested mounts are not a conflict: a shallower path is ordered before a deeper one so the deeper
mount isn't shadowed.

See [Configuration Errors](Configuration-Errors) for how wip reports a rejected file.

### Mirroring a host directory into a volume

A volume can declare the host directory it is mirrored from. Editing stays on the host; the
sandboxes read the volume, which is native storage inside the VM rather than a bind mount shared
over virtiofs — the same reason [`sync:`](Source-Sync) exists for the stack.

```yaml
volumes:
  - name: project
    persistent: true
    mount: /workspace
    sync:
      source: .            # relative to wip.yml's directory; default "."
      image: alpine-rsync  # required; the mirror runs rsync from this image
      exclude: [.git, node_modules]
```

| Key | Required | Contract |
|---|---|---|
| `source` | no | Host directory, expanded against the `wip.yml` directory. Default `.`. Must exist and cannot contain commas |
| `mount` | no | Canonical absolute Linux path where the mirror sees the host tree, read-only. Default `/host-src`. Must not overlap the volume's `mount` and cannot contain commas or colons |
| `image` | yes | The mirror's own image, which has to provide `rsync`. Must not start with `-` |
| `exclude` | no | `--exclude` patterns (non-empty strings without control characters; must not start with `-`) |
| `delete` | no | Explicit YAML boolean (`true` or `false`). Whether the mirror deletes what the host no longer has. Default `true` |

`image` is required rather than borrowed from a sandbox: the mirror runs in a throwaway container
of its own, and the images that mount the volume are not guaranteed to carry `rsync`.

Declaring it mirrors nothing. `wip volume sync NAME` runs one pass, over the volume that already
exists — it creates no storage, so `wip volume create` (or `wip sandbox create`) comes first. The
sandboxes that mount the volume keep running, and the host side is mounted read-only, so a mirror
never writes back to your tree. Re-run it whenever the host tree has moved on; there is no watch
mode for a declared volume.

> **`delete: true` is the default, and it empties what the source does not have.** The mirror makes
> the volume match the host directory, so anything written inside the sandbox under that mount is
> removed on the next pass. Keep a sandbox's own work on a different volume.

## Persistence

What survives which operation is the thing worth being precise about:

| | `stop` → `create` | `destroy` → `create` |
|---|---|---|
| The container | kept, then resumed | removed, then a new one is run |
| Anything installed inside the container | still there | **gone** with the container layer |
| `persistent: true` volumes | kept | **kept**, and reused |
| `persistent: false` volumes | kept | fresh, once the last referencing container is gone |

So the rule for a sandbox you rely on: **put it in the image, or put it on a persistent volume.**
A package installed by hand into a running sandbox is gone the moment you `destroy` it.

### Changing an existing sandbox

Mounts, network attachments, `command:`, and `entrypoint:` are fixed when the container is created.
Editing `wip.yml` never mutates a container that already exists:

| Changed key | Behavior on an existing sandbox |
|---|---|
| `volumes:` | `wip sandbox create` refuses the container whose mounts no longer match (`destroy`, confirm absence, then `create`) |
| `network:` | `create`, `exec`, and `attach` refuse a container not attached to **exactly** the declared network (`destroy`, confirm absence, then `create`) |
| `command:` / `entrypoint:` | `create`, `exec`, and `attach` verify `Config.Cmd` / `Config.Entrypoint` against the declaration and refuse drift (`destroy`, confirm absence, then `create`). Removing `command:` or `entrypoint:` from `wip.yml` is not checked against the image's own default |
| `image:` | `wip sandbox create` keeps the existing container and does not recreate it; run `destroy` then `create` to switch images (`wip security scan` does check `Config.Image`) |

### Keeping a tool's own configuration

If a CLI inside the sandbox writes configuration or credentials, and that has to outlive the
container, mount a persistent volume over the directory it writes to:

```yaml
volumes:
  - name: tool-config
    persistent: true
    mount: /home/user/.config/example-tool

sandboxes:
  - name: first
    image: example/tool:1
    volumes: [tool-config]
```

Know where that directory actually is for the tool you are using — the path above is an example,
not a convention wip imposes.

> **A persistent volume holding credentials is a secret store.** It outlives the container by
> design, it is shared with every sandbox that mounts it, and wip neither encrypts it nor masks
> what is inside it. Restrict access to the machine it lives on, mount it only in the sandboxes
> that need it, keep it out of anything you publish, and prefer a short-lived credential where the
> tool supports one. (`wip config` masks secrets it can recognise in `wip.yml` — see
> [Secret Masking](Secret-Masking) — which says nothing about the contents of a volume.)

## Declared storage on its own

Volumes can be driven directly, without going through a sandbox — see [`wip volume`](wip-volume)
for output format, failure cases, and `.wip/volume-usage` tracking:

```
wip volume create NAME
wip volume status NAME
wip volume destroy NAME
wip volume reconcile NAME
wip volume sync NAME
```

`wip sandbox create` already ensures the volumes its sandbox references, so reach for these when
you want to prepare or inspect storage independently of the container that uses it. The ephemeral
cleanup pass is `reconcile`. `volume destroy` explicitly deletes unreferenced owned storage,
including persistent volumes. `volume sync` mirrors a declared `sync` source into the volume.

## Related

- [wip sandbox](wip-sandbox) — creating, running, stopping, relaying, and destroying
- [wip volume](wip-volume) — managing declared volume storage directly
- [Configuration Reference](Configuration-Reference) — every other `wip.yml` key
- [docs/sandbox-volume-contract.md](https://github.com/slidict/wip/blob/main/docs/sandbox-volume-contract.md) — the full configuration and ownership contract
- [docs/volume-lifecycle.md](https://github.com/slidict/wip/blob/main/docs/volume-lifecycle.md) — declared volume storage in detail
- [docs/sandbox-network-isolation.md](https://github.com/slidict/wip/blob/main/docs/sandbox-network-isolation.md) — internal network boundary, IPv4-only scope, and fail-closed checks
- [docs/herdr-agent-status-reporting.md](https://github.com/slidict/wip/blob/main/docs/herdr-agent-status-reporting.md) — sandbox report relay protocol and security boundary