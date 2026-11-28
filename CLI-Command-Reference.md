# CLI Command Reference

Find command syntax, options, and behavior by mode.

## Commands

| Command | Description | Page |
|---|---|---|
| `wip init [--force] [--template NAME]` or `wip init --ai [--url URL] [--allow-remote-ai]` | Write a starter `wip.yml` | [wip init](wip-init) |
| `wip version` / `wip --version` | wip's version, plus WSLC's if detectable | [wip version](wip-version) |
| `wip doctor [--url URL]` | Diagnose WSL2, WSLC, configuration, architecture, Git, and AI availability | [wip doctor](wip-doctor) |
| `wip help` or `wip help --ai [--url URL] [--allow-remote-ai] [--no-cache] [QUESTION...]` | Show `--help`, or ask a local AI server how to use wip | [wip help](wip-help) |
| `wip manual` | Download the wiki manual so `wip help --ai` can answer offline | [wip manual](wip-manual) |
| `wip config` | Print the effective configuration (secrets masked) | [wip config](wip-config) |
| `wip build [--no-cache] [-- OPTIONS]` | Build the configured image | [wip build](wip-build) |
| `wip up [-d] [--sync] [--no-sync] [--no-cache] [--watch] [--interval N]` | Start the stack | [wip up](wip-up) |
| `wip ps` / `wip status` | Show stack status | [wip ps](wip-ps) |
| `wip restart` | Stop and start the stack in the background | [wip restart](wip-restart) |
| `wip stop` | Stop containers without removing them | [wip stop](wip-stop) |
| `wip down [--terminate-session]` | Stop and remove containers | [wip down](wip-down) |
| `wip exec [--interactive] [--no-interactive] COMMAND...` | Run a command in the running container | [wip exec](wip-exec) |
| `wip run [--interactive] [--no-interactive] [COMMAND...]` | Run a command in a fresh container | [wip run](wip-run) |
| `wip shell` | Open a shell, falling back `bash` → `sh` | [wip shell](wip-shell) |
| `wip logs [-f] [--no-follow] [SERVICE...]` | Show or follow container logs | [wip logs](wip-logs) |
| `wip sync [-w] [--interval N]` | Mirror the source into the sync volume | [wip sync](wip-sync) |
| `wip dispatch [NAME [ARGS...]]` | Run an interaction explicitly | [wip dispatch](wip-dispatch) |
| `wip sandbox create\|list\|status\|exec\|attach\|stop\|destroy` | Manage named sandboxes declared in `wip.yml` | [wip sandbox](wip-sandbox) |
| `wip sandbox relay NAME [--upstream PATH]` | Forward sandbox reports to Herdr | [wip sandbox](wip-sandbox) |
| `wip security tools` / `wip security scan` | Run a pinned scanner (ZAP or Nuclei) against a sandbox on an internal network | [wip security scan](wip-security-scan) |
| `wip volume create\|status\|destroy\|reconcile\|sync` | Manage declared volume storage, and mirror a declared host source into it | [wip volume](wip-volume) |
| `wip NAME ARGS...` | Run `interaction.NAME` | [Interactions](Interactions) |

## Cross-cutting

- [Global Options](Global-Options) — `--config`, `--env-file`, `--debug`, `--debug-log`, `--quiet`, and where they may appear
- [Debug Output](Debug-Output) — reading `--debug`, resource snapshots, telling wip overhead from container time
- [TTY Allocation](TTY-Allocation) — how `interactive:`, `--no-interactive`, and real-TTY detection combine

## Availability by mode

| Command | `container` | `compose-native` | `compose` |
|---|---|---|---|
| `init` `version` `doctor` `help` `manual` `config` | ✔ | ✔ | ✔ |
| `build` | ✔ | ✔ | ✔ (direct WSLC build) |
| `up` | ✔ | ✔ | ✔ (no `--watch`) |
| `ps` / `status`, `restart` | ✔ | ✔ | ✔ (bridged) |
| `stop` `down` | ✔ | ✔ | ✔ (bridged) |
| `exec` `shell` | ✔ | ✔ | ✔ (bridged) |
| `run` | ✔ real `--rm` | ✔ real `--rm` | falls back to `exec` |
| `logs` | ✔ (one container) | ✔ (one service) | ✔ (multi-service) |
| `sync` | ✔ | ✔ | ✔ (`mode: run` only) |
| `dispatch` | ✔ | ✔ | ✔ (`type: exec` only) |
| `sandbox` `volume` | ✔ | ✔ | ✔ |

## Exit codes

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | a wip-level failure (`ConfigException`, `wip doctor` found a `[FAIL]`) |
| `127` | the resolved binary couldn't be executed |
| `130` | interrupted (`Ctrl-C`) |
| `128 + N` | the child was killed by signal `N` |
| anything else | passed through from `wslc` / the child process |

`wip` exits with the child's exit code for the command-running paths, so `wip rspec` fails your CI
step exactly when `rspec` does.

## Command name resolution

An unrecognized first argument is routed to `dispatch`, which is what makes `wip rspec` work
without a `dispatch` prefix. Built-in names take precedence. The `shell` and `build` commands can
use their same-named definitions. See [wip dispatch](wip-dispatch).
