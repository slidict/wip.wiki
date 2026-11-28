# Troubleshooting & FAQ

Start here when something failed. Each error has its own page with cause, fix, and verification.

## First step, always

```bash
wip doctor
```

It checks WSL2, the display language, your configuration, the `wslc` binary, where the project
lives, the compose file, the sync source, Git, and the local AI server in one pass. See [wip doctor](wip-doctor) for what every line means.

Then, if a specific command is failing:

```bash
wip <the failing command> --debug
```

See [Debug Output](Debug-Output).

## By error message

| Message (or symptom) | Page |
|---|---|
| `WSLC was not found. Checked: …` | [WSLC Not Found](WSLC-Not-Found) |
| `pull access denied`, `insufficient_scope`, `authorization failed` | [Registry Authentication](Registry-Authentication) |
| `no matching manifest for linux/amd64` (or `arm64`) | [Architecture Mismatch](Architecture-Mismatch) |
| `0x8007000e`, "too many mounted volumes" | [Volume Limit Reached](Volume-Limit-Reached) |
| `rsync: not found`, `executable file not found … rsync` | [rsync Not Found](rsync-Not-Found) |
| `wip.yml was not found (searched from … to the filesystem root)` | [Config File Discovery](Config-File-Discovery) |
| Anything mentioning a `wip.yml` / `compose.yml` key | [Configuration Errors](Configuration-Errors) |
| `Unknown command: NAME` | [wip dispatch](wip-dispatch) |
| `` `wip logs` outside mode: compose takes at most one SERVICE `` | [wip logs](wip-logs) |

## By symptom

| Symptom | Where to look |
|---|---|
| Boot takes minutes; CPU/memory/IO all idle | [Fixing a Slow Boot](Fixing-a-Slow-Boot) |
| Every build copies far too many files | [Dockerignore](Dockerignore), [Build Context Caching](Shadow-Build-Context) |
| The app can't resolve `db` / `redis` by hostname | [Networking](Networking) |
| A new `ports:` / `volumes:` / `env:` entry has no effect | `wip down && wip up -d` — see [wip down](wip-down) |
| Files the container writes keep disappearing | [Source Sync](Source-Sync) — one-way mirror with `--delete` |
| Host edits don't reach the container | [Continuous Sync](Continuous-Sync) |
| `rails console` exits immediately with an EOF error | [TTY Allocation](TTY-Allocation) |
| `wip <name>` runs a built-in instead of my command | [wip dispatch](wip-dispatch) |
| `wip up --watch` never restarts anything | [Restart Policies](Restart-Policies) |
| A compose service is missing from `wip config` | [Compose Profiles](Compose-Profiles) |
| A `${VAR}` in compose.yml came out empty | [Compose Variable Interpolation](Compose-Variable-Interpolation) |
| `wip run` says it's exec'ing instead | [Compose Mode](Compose-Mode) — expected there |

## Environment problems

### `[FAIL] WSL2 is not available`

wip looks for `wsl.exe` in `System32`, `Program Files\WSL`, the Store package and the app
execution alias (never `PATH`), runs `wsl.exe --status`, and got no `wsl.exe` or a non-zero exit. A zero exit means WSL is installed; it does not
prove your distro is WSL2, so check both from PowerShell:

```powershell
wsl --status
wsl -l -v
wsl --set-version <distro> 2
```

### `[FAIL] Project is on the WSL filesystem (…)`

`wip.yml` sits under `\\wsl.localhost\…` or `\\wsl$\…`. Move the project onto a Windows drive —
see [Running from a WSL2 Shell](Running-from-a-WSL2-Shell).

### `[OK] Display language: not English (…)`

Informational, never a warning or failure. Windows' UI language is not English, so raw output
from `wslc`, `docker` or `rsync` quoted in wip's messages may be in another language. Mention it
when you [report an issue](Reporting-Issues).

## Questions rather than errors

See [FAQ](FAQ).

## Nothing here covers it

See [Reporting Issues](Reporting-Issues) for what to include in a bug report.
