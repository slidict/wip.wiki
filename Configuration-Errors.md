# Configuration Errors

wip reports invalid configuration and invalid command options as `ConfigException` messages.
Many checks run when the configuration loads. Some run when a command needs the setting.

Reproduce any of these quickly with:

```bash
wip config      # or wip doctor, which reports them as [FAIL]
```

## File and version

| Message | Cause |
|---|---|
| `wip.yml was not found (searched from … to the filesystem root)` | No `wip.yml` in the current directory or any ancestor. Use `--config PATH`. See [Config File Discovery](Config-File-Discovery). |
| `Could not parse /path/wip.yml: …` | Invalid YAML. Note aliases are **disabled** in `wip.yml` — a merge using an alias fails here. |
| `Unsupported configuration version: 2` | Only `version: 1` exists. |

### YAML safety limits

Every YAML document wip reads (`wip.yml`, `compose.yml`, and `wip init --ai` output) is parsed with
fixed limits, so a hostile or broken file fails fast instead of exhausting memory:

| Message | Limit |
|---|---|
| `Could not parse /path/wip.yml: YAML file size exceeds the limit of 1048576` | 1 MiB per file (`input size` for generated text) |
| `Could not parse /path/wip.yml: YAML nesting exceeds the limit of 100` | 100 levels of nesting |
| `Could not parse /path/wip.yml: YAML total node count exceeds the limit of 150000` | 150,000 nodes in the document |
| `Could not parse /path/wip.yml: YAML scalar length exceeds the limit of 262144` | 256 KiB per scalar value |
| `Could not parse /path/wip.yml: YAML sequence element count exceeds the limit of 50000` | 50,000 items in one list |
| `Could not parse /path/wip.yml: YAML mapping element count exceeds the limit of 50000` | 50,000 keys in one mapping |
| `Could not parse /path/compose.yml: YAML merge expansion exceeds the limit of 1000000` | 1,000,000 entries copied by `<<:` merge keys (compose.yml only, where aliases are allowed) |

## Mode

| Message | Cause |
|---|---|
| `mode must be one of container, compose, compose-native` | Typo in `mode:`. |
| `mode: compose requires a compose: block` | The mode is set but `compose:` is missing. |
| `a compose: block requires mode: compose or compose-native` | `compose:` present with `mode: container` (or no `mode:`). |

## Dependencies

| Message | Cause |
|---|---|
| `dependencies must be a mapping` | `dependencies:` is a list or scalar. |
| `container: must be a string` | `container:` is a mapping or list instead of a name — most often an [AI-generated](AI-Assisted-Initialization) candidate that nested a dependency's keys directly under `container:` instead of under `dependencies:`. |
| `container: must be set when dependencies: has entries` | No default exists — name the primary entry. See [Dependencies](Dependencies). |
| `dependencies.app must be a mapping` | An entry is a scalar or list. |
| `dependencies.app must set image` | Every entry needs a non-empty `image`. |
| `No dependencies.app entry (check container: in wip.yml)` | `container:` names an entry that doesn't exist. |
| `Configured container must not be empty` / `container: must be set in wip.yml` | Reached a command needing the primary container with none set. |
| `Unknown dependency: redis` | An internal lookup for a name not in `dependencies:`. |
| `Configured network must not be empty` | A network operation with `network:` empty. |

## Commands / interactions

| Message | Cause |
|---|---|
| `commands is mutually exclusive with interaction — pick one` | Both keys declared. See [Interactions](Interactions). |
| `commands must be a mapping` | The block is a list or scalar. |
| `commands.rspec must be a mapping` | An entry is a scalar. |
| `Invalid command type for migrate: exectue` | `type:` must be `exec`, `run`, or `build`. |
| `Unknown command: nope` | `wip nope` with no matching interaction. See [wip dispatch](wip-dispatch). |
| `Build image/tag must not be empty` | A build command with neither `tag` nor an inherited `image`. |
| `commands.migrate: type 'run' is not supported in compose mode (use \`wslc-compose build\`/\`up --build\` directly)` | Only `type: exec` works under `mode: compose`. |

## Compose block

| Message | Cause |
|---|---|
| `compose must be a mapping` | `compose:` is a scalar or list. |
| `compose.service must not be empty` | Required in both compose modes. |
| `compose is mutually exclusive with dependencies` | Pick one orchestration path. |
| `compose is mutually exclusive with network` | Under compose-native, the network comes from `compose.project`. See [Networking](Networking). |
| `compose.command must not be empty` | Required under `mode: compose`. |
| `compose.command is not used under mode: compose-native (wip drives wslc directly — there's no external compose binary to name)` | Remove it. |
| `compose mode: no compose file found next to /path/wip.yml (looked for compose.yml, compose.yaml, docker-compose.yml, docker-compose.yaml)` | Set `compose.file`, or put a compose file next to `wip.yml`. |
| `compose.service 'seed' is gated behind profiles: … but wip has no --profile flag to activate one` | See [Compose Profiles](Compose-Profiles). |

## compose.yml parsing (compose-native only)

| Message | Cause |
|---|---|
| `Compose file not found: /path/compose.yml` | `compose.file` points at a missing file. |
| `Could not parse /path/compose.yml: …` | Invalid YAML. Aliases **are** enabled here. |
| `compose.yml: services: must be a mapping` | Missing or malformed `services:`. |
| `compose.yml: services.app must be a mapping` | A service is a scalar. |
| `compose.yml: services.app has unsupported key(s): deploy, env_file` | Outside the supported subset. See [Compose File Support](Compose-File-Support). |
| `compose.yml: services.app must set image or build` | One is required. |
| `compose.yml: services.app.build must be a string or mapping` | `build:` is a list. |
| `compose.yml: services.app.build has unsupported key(s): target` | Only `context`, `dockerfile`, `args`. See [Compose Build](Compose-Build). |
| `compose.yml: services.app.ports must be an array` | Scalar `ports:`. |
| `compose.yml: services.app.volumes only supports short syntax ("host:container"), not long-syntax mappings` | Rewrite as strings. |
| `compose.yml: services.app.profiles must be an array of strings` | Malformed `profiles:`. |
| `compose.yml: services.app.environment must be a mapping or an array of KEY=VALUE` | Wrong shape. |
| `compose.yml: services.app.environment.FOO must have a value (host environment pass-through is not supported)` | A null mapping value. See [Env Files](Env-Files). |
| `compose.yml: services.app.environment entries must be KEY=VALUE` | A bare key in the array form. |
| `compose.yml: services.app.build.args …` | Same rules as `environment:`. |
| `compose.yml: services.app.depends_on must be an array or a mapping` | Wrong shape. |
| `compose.yml: services.app depends_on unknown service 'databse'` | Typo, or the service isn't defined. |
| `compose.yml: services.app.depends_on.db: condition 'service_completed_successfully' is not supported (only service_started, service_healthy)` | See [Compose Depends On](Compose-Depends-On). |
| `compose.yml: services.app depends_on 'db' with condition: service_healthy, but that service has no healthcheck: configured` | Target service needs a `healthcheck:` block. See [Healthchecks](Healthchecks). |
| `compose.yml: services.app depends_on 'x', gated behind profiles: (…) wip never activates (no --profile flag)` | See [Compose Profiles](Compose-Profiles). |
| `compose.yml: services.app is part of a depends_on cycle` | Circular dependency. |
| `compose.yml contains a self-referential YAML alias` | An anchor that refers to itself. See [Compose Variable Interpolation](Compose-Variable-Interpolation). |

## Healthchecks

Messages are prefixed with `dependencies.<name>.healthcheck` (in `wip.yml`) or
`<compose-file>: services.<name>.healthcheck` (in `compose.yml`). See [Healthchecks](Healthchecks).

| Message | Cause |
|---|---|
| `<prefix> must be a mapping` | `healthcheck:` is a scalar or sequence. |
| `<prefix> has unsupported key(s): <keys>` | Only `test`, `interval`, `timeout`, `retries`, `start_period` are supported. |
| `<prefix>.test must be a string or a non-empty array` | `test:` missing, null, or empty array. |
| `<prefix>.test: CMD needs at least one argument` / `<prefix>.test: CMD-SHELL takes exactly one command` | Wrong arity for `CMD` or `CMD-SHELL`. |
| `<prefix>.test array must start with CMD, CMD-SHELL, or NONE` | Unrecognized array form in `test:`. |
| `<prefix>.interval\|timeout must be a positive number` / `<prefix>.start_period must not be negative` | Non-positive `interval`/`timeout` or negative `start_period`. |
| `<prefix>.<key> must be a number of seconds or a duration string` / `<prefix>.<key> must be a number of seconds or a duration string (e.g. "10s", "1m30s")` | Invalid type or unparseable duration string for `interval`, `timeout`, or `start_period`. |
| `<prefix>.retries must be a whole number` / `<prefix>.retries must be a positive number` | `retries:` is non-numeric (e.g. a duration string) or ≤ 0. |
| `dependency '<name>' did not become healthy after <n> attempt(s) (last check exited <code>\|timed out)[: <line>]` | Runtime failure during `wip up` after exceeding `retries` past `start_period`. |

## Sync

| Message | Cause |
|---|---|
| `sync must be a mapping` | `sync:` is a scalar or list. (`sync: {}` is valid.) |
| `sync.target must be an absolute path` | Must start with `/`. |
| `sync.mount must be an absolute path` | Must start with `/`. |
| `sync.target must not contain colons` / `sync.mount must not contain colons` | A `:` would split the `-v` spec. |
| `sync.volume must not contain colons` | Same reason; the volume name is the first part of the spec. |
| `sync.mount must differ from sync.target` | They'd shadow each other. |
| `sync.interval must be a positive number` | Non-numeric or ≤ 0. |
| `sync.mode must be one of exec, run` | Typo. See [Sync Modes](Sync-Modes). |
| `sync.mode: exec needs mode: container (compose owns its services' mounts …)` | Under `mode: compose`, only `run` works. |
| `sync.image or sync.build is required under mode: compose (there's no dependencies: entry to borrow the mirror container's image from)` | Name an image. |
| `sync.build must be a mapping` | Wrong shape. |
| `sync.build.dockerfile must not be empty` | Required when `sync.build` is present. |
| `No sync: block configured in wip.yml` / `` `wip sync` needs a sync: block in wip.yml `` | Running a sync operation without configuring it. |
| `No sync.build configured in wip.yml` | An internal build request with no `sync.build`. |

## Build context

| Message | Cause |
|---|---|
| `commands.build.shadow_context is no longer supported — the build context is always staged to a local cache now, so remove the key` | A v1 `shadow_context:` key on any `commands:`/`interaction:` entry. Delete it; caching is automatic. See [Build Context Caching](Shadow-Build-Context). |
| `compose.yml: services.app.build has unsupported key(s): shadow_context` | The same v1 key under a compose-native `build:`. Delete it. |

## Sandboxes, volumes and networks

| Message | Cause |
|---|---|
| `resource_namespace must be a nonempty string without control characters` / `resource_namespace must match [a-z][a-z0-9_-]{0,62}` | Missing or invalid `resource_namespace:` when `volumes:`, `networks:`, or `sandboxes:` is declared. See [Sandboxes](Sandboxes). |
| `volumes must be a sequence` / `networks must be a sequence` / `sandboxes must be a sequence` | Resource block is a mapping or scalar instead of a sequence. |
| `<path> entries must be mappings` / `<path> entry contains an unsupported key` | Malformed entry or unknown key in `volumes:`, `volumes.<name>.sync`, `networks:`, or `sandboxes:`. |
| `<path>.name must match [a-z][a-z0-9_-]{0,62}` / `Duplicate volume\|network\|sandbox name: <name>` | Invalid or repeated resource name. |
| `volumes.<name>.persistent must explicitly be true or false` | `persistent:` missing or not a YAML boolean. |
| `volumes.<name>.mount cannot contain commas` / `volumes.<name>.mount must be a canonical absolute Linux path` | Non-canonical or comma-containing mount destination. |
| `volumes.<name>.sync.source cannot contain commas` / `volumes.<name>.sync.mount cannot contain commas\|colons` | Disallowed punctuation in a declared volume's `sync:` block. |
| `volumes.<name>.sync.mount must be a canonical absolute Linux path` / `must not overlap the volume's own mount` | Invalid or overlapping mirror source mount. |
| `volumes.<name>.sync.image must not start with '-'` / `volumes.<name>.sync.exclude entries must not start with '-'` | Leading `-` would be parsed as a backend flag. |
| `volumes.<name>.sync.exclude entries must be nonempty strings without control characters` / `volumes.<name>.sync.delete must explicitly be true or false` | Invalid `exclude` item or non-boolean `delete:`. |
| `networks.<name>.internal must explicitly be true or false` | `internal:` missing or not a YAML boolean. |
| `sandboxes.<name> references an undefined volume` / `repeats volume <v>` / `has conflicting mount destinations` | Undeclared volume, duplicate volume reference, or two volumes with the same `mount:` in one sandbox. |
| `sandboxes.<name>.report_relay must explicitly be true or false` | Non-boolean `report_relay:`. |
| `sandboxes.<name> references an undefined network: <n>` / `references network <n>, which is not internal` | Sandbox references a missing network or one with `internal: false`. |
| `sandboxes.<name>.entrypoint must be a nonempty executable string without whitespace, control characters or a leading '-'; put arguments in command` | Invalid `entrypoint:` value. |
| `sandboxes.<name>.command must be a sequence of arguments` / `must not be empty` / `entries must be nonempty strings without control characters; quote numbers and booleans, as in [sleep, '600']` / `first argument must not contain whitespace...` | Invalid `command:` argv list. |
| `Unknown sandbox: <name>` / `Sandbox image must not start with '-'` / `Sandbox <name>: volume <v> destination cannot be '/'` | Runtime sandbox checks on `wip sandbox` commands. |
| `Sandbox <name>: entrypoint requires command; the override clears the image's CMD...` | `entrypoint:` declared without `command:` (enforced at `wip sandbox create`). |
| `Sandbox <name> does not declare report_relay: true` / `sandbox relay needs Herdr's socket: pass --upstream or set HERDR_SOCKET_PATH` / `sandbox relay needs HERDR_PANE_ID: ...` | Missing relay opt-in or host Herdr environment for `wip sandbox relay`. |
| `Unknown volume: <name>` / `Volume <name>: no sync is declared; add volumes.<name>.sync to mirror a host directory` / `Volume <name>: sync source directory does not exist: <path>` | Missing declaration, missing `sync:` block, or absent host directory on `wip volume`. |

## Runtime restrictions

| Message | Cause |
|---|---|
| `` `wip logs` outside mode: compose takes at most one SERVICE … `` | `wslc` follows one container at a time. Pass one, or none for the primary container. See [wip logs](wip-logs). |
| `` `wip up --watch` is not supported under mode: compose … `` | See [Restart Policies](Restart-Policies). |
| `--interval must be a positive number` | On `wip up --watch` or `wip sync --watch`. |

## Other wip errors

The first two errors below use `WipException`. Binary lookup failures use its subclass
`CommandNotFoundException`.

| Message | Cause |
|---|---|
| `/path/wip.yml already exists (use --force to overwrite)` | [wip init](wip-init) protecting your file. |
| `unknown --template "python" (valid: rails, ruby, node, rust, csharp)` | [wip init](wip-init). |
| `WSLC was not found. Checked: …` | `CommandNotFoundException` — see [WSLC Not Found](WSLC-Not-Found). |

## Related

- [Configuration Reference](Configuration-Reference)
- [wip doctor](wip-doctor)
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
