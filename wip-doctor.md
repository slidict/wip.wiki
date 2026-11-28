# wip doctor

Diagnoses the environment and the configuration, one line per check.

```
wip doctor [--url URL]
```

```console
$ wip doctor
[OK] WSL2 is available
[OK] Architecture: linux/amd64
[OK] Display language: English
[OK] Loaded wip.yml
[OK] Found wslc.exe
[OK] WSLC is available
[OK] Sync source /home/me/app mirrors into volume app-src at /app
[OK] Git is available
[WARN] No local AI server found at 'http://localhost:11434/v1'. Start Ollama (`ollama serve`) or
       LM Studio's local server, or set WIP_AI_BASE_URL to another OpenAI-compatible server's URL.
       `wip init --ai` will not work until then.
```

## Flags

### `--url URL`

Overrides `WIP_AI_BASE_URL` for the [local AI check](#10-local-ai-opt-in) below, for that one run:

```bash
wip doctor --url http://localhost:1234/v1   # LM Studio's default port
```

## Levels and exit code

| Level | Meaning |
|---|---|
| `[OK]` | fine |
| `[WARN]` | worth knowing, doesn't block |
| `[FAIL]` | blocks execution |

**Exit `1` if any check failed; otherwise `0`** — warnings alone still exit `0`, so
`wip doctor && wip up -d` is safe in a script.

## The checks, in order

### 1. WSL2

```
[OK]   WSL2 is available
[FAIL] WSL2 is not available
```

wip checks WSL2 availability with `wsl.exe --status`.

### 2. Architecture

```
[OK] Architecture: linux/amd64
```

Informational, **always `[OK]`**. Reported as `linux/amd64` / `linux/arm64` (or `linux/<host_cpu>`
for anything else). Compare it against your image when a container refuses to start — see
[Architecture Mismatch](Architecture-Mismatch).

### 3. Display language

```
[OK] Display language: English
```

The check is informational. If your display language is not English, output from tools such as
WSLC, Docker, and rsync may appear in another language.

### 4. Configuration

```
[OK]   Loaded wip.yml
[FAIL] wip.yml was not found (searched from … to the filesystem root)
[FAIL] container: must be set when dependencies: has entries
[FAIL] No dependencies.app entry
[FAIL] compose.service 'app' has no matching service in compose.yml
```

Any `ConfigException` surfaces here as a `[FAIL]` with the exact message, and the remaining
config-dependent checks are skipped. Catalog: [Configuration Errors](Configuration-Errors).

### 5. WSLC binary

```
[OK]   Found wslc.exe
[OK]   WSLC is available
[FAIL] WSLC was not found. Checked: …
[FAIL] WSLC version failed
```

First resolves `wslc.command`, then actually runs `<binary> version`. "Found" but "version failed"
means the file exists and is executable but doesn't respond — usually a broken or partial install.
See [WSLC Not Found](WSLC-Not-Found).

### 6. Compose (`mode: compose` only)

```
[OK]   Found wslc-compose
[OK]   compose command is available
[OK]   Found compose file /home/me/app/compose.yml
[FAIL] compose command was not found. Checked: …
[FAIL] Compose file not found: /home/me/app/compose.yml
```

Resolves and version-checks `compose.command`, then confirms the compose file exists. wip does
**not** parse the file in this mode — that's the external tool's job.

### 7. Compose (`mode: compose-native` only)

```
[OK]   Found compose file /home/me/app/compose.yml
[OK]   Parsed compose file
[FAIL] compose.yml: services.app has unsupported key(s): healthcheck
```

Here wip does parse it, so every rule on [Compose File Support](Compose-File-Support) is checked.
Parsing is skipped if the file wasn't found.

### 8. Sync (only when `sync:` is configured)

```
[OK]   Sync source /home/me/app mirrors into volume app-src at /app
[FAIL] Sync source not found: /home/me/app/src
[WARN] sync.image/sync.build only cover `wip up`'s one-time pre-boot mirror …
```

The warning fires when `sync.mode: exec` is combined with `sync.image` / `sync.build` — a common
misunderstanding worth its own explanation on [Sync Modes](Sync-Modes).

### 9. Git

```
[OK]   Git is available
[WARN] Git is not available to the WSLC build environment
```

**A warning, never a failure.** Many images fetch dependencies from Git during a build (Bundler
`git:` gems, Go modules, npm `git+https:` deps), and those builds fail confusingly without it — but
plenty of projects never touch Git in a build, so it can't be fatal.

### 10. Local AI (opt-in)

```
[OK]   Local AI server at 'http://localhost:11434/v1' is available (model: llama3.1)
[WARN] No local AI server found at '…'. Start Ollama (`ollama serve`) or LM Studio's local server,
       or set WIP_AI_BASE_URL to another OpenAI-compatible server's URL. `wip init --ai` will not
       work until then.
[WARN] No model configured, and the server has no model loaded either. Set WIP_AI_MODEL to a model
       name already pulled or loaded in your local AI server, e.g. WIP_AI_MODEL=llama3.1.
```

**Always a warning, never a failure** — [`wip init --ai`](wip-init) is opt-in, so a missing server
or model here doesn't affect anything else `doctor` checks. Full configuration, auto-discovery
behavior, and troubleshooting: [AI-Assisted Initialization](AI-Assisted-Initialization).

## Reading a failure

`wip doctor` reports; it doesn't fix. Each `[FAIL]` maps to a page:

| Failure | Page |
|---|---|
| WSL2 | [Troubleshooting & FAQ](Troubleshooting-and-FAQ) |
| WSLC not found | [WSLC Not Found](WSLC-Not-Found) |
| Config errors | [Configuration Errors](Configuration-Errors) |
| compose parse errors | [Compose File Support](Compose-File-Support) |
| Sync source missing | [Source Sync](Source-Sync) |

## Related

- [wip config](wip-config) — what wip resolved, once doctor says the config loads
- [wip help](wip-help) — `--ai`, asking a local AI server how to use wip instead of generating a config
- [AI-Assisted Initialization](AI-Assisted-Initialization) — the local AI check, in full
- [Reporting Issues](Reporting-Issues) — `wip doctor` output belongs in every bug report
