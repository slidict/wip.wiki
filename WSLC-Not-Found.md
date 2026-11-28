# WSLC Not Found

```
WSLC was not found.

Checked:
  C:\WINDOWS\system32\wslc.exe
  wslc.exe
  wslc

Install or update the WSL container tooling with:

  wsl --update

If Microsoft Store updates are unavailable, download the stable release from GitHub:

  wsl --update --web-download

WSLC is generally available in WSL 3.0.1 and later. Check your version with:

  wsl --version

Then run:

  wip doctor
```

Any command that runs `wslc` fails with this when the binary can't be resolved. `init`, `config`,
`help` and `manual` don't need it, `wip doctor` reports it as a `[FAIL]` line, and
[`wip version`](wip-version) still prints wip's own version — see
[Config File Discovery](Config-File-Discovery).

## The lookup order

With `wslc.command: auto` (the default), wip tries, in order:

1. `wslc.exe` in the Windows `System32` directory — checked directly
2. `wslc.exe` — searched across `PATH`
3. `wslc` — searched across `PATH` (on Windows, also with each `PATHEXT` suffix)

The first one found wins. `PATH` entries that are not fully qualified are skipped.

With any other value, that exact value must resolve — there is no fallback:

```yaml
wslc:
  command: C:\Program Files\WSL\wslc.exe
```

```
WSLC was not found.

Checked:
  C:\Program Files\WSL\wslc.exe

Install or update the WSL container tooling with:
…
```

## Values wip refuses

`wslc.command` comes from `wip.yml`, which is part of the project tree, so wip accepts only a bare
name (searched on `PATH`) or an absolute path on a drive.

**A relative path** — including a Linux-style `/mnt/c/...` path, which on Windows is not fully
qualified:

```
WSLC was configured as a relative path, which wip refuses: "/mnt/c/Tools/wslc/wslc.exe"

Configure an absolute path, or a bare name to search for on PATH. A relative
path would be resolved against whatever directory wip was run from, so a wip.yml
in a cloned repository could choose a binary inside that repository.
```

**A UNC or device path** (`\\server\share\...`, `\\?\...`, `\\.\...`):

```
WSLC was configured as a network or device path, which wip refuses: "\\server\share\wslc.exe"

Configure an absolute path on a drive, such as C:\, or a bare name to search for
on PATH. A UNC or device path lets a wip.yml in a cloned repository run a binary
from another machine.
```

A mapped network drive (`Z:\...`) is accepted. Details:
[Config File Discovery](Config-File-Discovery).

## Diagnosing

**Is it there at all?** From PowerShell:

```powershell
Get-Command wslc.exe, wslc -All
Test-Path C:\Windows\System32\wslc.exe
wslc version
wsl --version
```

WSLC ships with WSL 3.0.1 and later. An older WSL has no `wslc.exe` to find.

## Fixes

### Install or update the tooling

```powershell
wsl --update
# or, if Microsoft Store updates are unavailable:
wsl --update --web-download
wsl --version
```

### Point at it explicitly

If it lives somewhere non-standard, use an absolute Windows path:

```yaml
wslc:
  command: C:\Tools\wslc\wslc.exe
```

Verify:

```powershell
Test-Path C:\Tools\wslc\wslc.exe
wip doctor
```

## "Found" but "version failed"

```
[OK] Found C:\WINDOWS\system32\wslc.exe
[FAIL] WSLC version failed
```

Different problem: the binary exists but `wslc version` doesn't succeed. Usually a partial or
broken install, or a stale shim on `PATH` shadowing the real binary. Check what you're actually
resolving:

```powershell
Get-Command wslc.exe, wslc -All
```

## Verify the fix

```console
$ wip doctor
[OK] Found C:\WINDOWS\system32\wslc.exe
[OK] WSLC is available
```

## Related

- [Config File Discovery](Config-File-Discovery) — the `wslc:` block
- [wip doctor](wip-doctor)
- [wip version](wip-version)
