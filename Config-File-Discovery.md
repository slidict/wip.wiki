# Config File Discovery

How wip finds `wip.yml`, what `version:` means, and how the `wslc:` block resolves the binary.

## Finding wip.yml

With no `--config`, wip starts in the current directory and walks **up** to the filesystem root,
taking the first `wip.yml` it finds. That's what makes this work:

```bash
cd my-project/app/models
wip rspec            # still uses my-project/wip.yml
```

If nothing is found:

```
wip.yml was not found (searched from /path/to/cwd to the filesystem root)
```

### Pointing at one explicitly

```bash
wip --config /path/to/wip.yml up
wip up --config /path/to/wip.yml
```

Global options such as `--config` can appear before or after the command. See
[Global Options](Global-Options).

The path is expanded against the current directory. `wip init --config PATH` writes there too.

### Paths are relative to wip.yml, not the cwd

Everything wip resolves from config is anchored to the directory holding `wip.yml`:

- `compose.file`
- `sync.source`
- a build command's `context`
- the `.env` file (unless `--env-file` overrides it)
- compose-native's default network name (the directory's basename)

This is what keeps behavior identical from any subdirectory.

## `version:`

```yaml
version: 1
```

Only `1` is supported. Omitting it is the same as `1`. Any other value:

```
Unsupported configuration version: 2
```

## YAML parsing rules

The loader rejects YAML aliases in `wip.yml`. For example, a merge using `<<: *defaults` fails:

```
Could not parse /path/wip.yml: YAML aliases are not allowed (found *defaults)
```

`compose.yml`, by contrast, *is* parsed with aliases enabled, because merge keys are common and
long-standing in real compose files. See [Compose File Support](Compose-File-Support).

An empty `wip.yml` is treated as an empty mapping, so defaults apply. Commands that need a
container or other settings still require those settings. The loader limits document size and
complexity. See [Configuration Errors](Configuration-Errors#file-and-version).

Mapping keys are stringified throughout, so `env: {PORT: 3000}` and `env: {"PORT": "3000"}` are
equivalent — and every `env` value is converted to a string.

Both files are also parsed with fixed size, nesting and element-count limits; exceeding one fails
with `Could not parse …: YAML … exceeds the limit of …`. See
[Configuration Errors](Configuration-Errors#yaml-safety-limits).

## The `wslc:` block

```yaml
wslc:
  command: auto
```

| Value | Behavior |
|---|---|
| `auto` (default) | on Windows, `System32\wslc.exe` first, then `wslc.exe` and `wslc` on `PATH` |
| any other name | must be executable on `PATH` |
| an absolute path | must be executable at that path |
| a relative path | refused — see below |
| a UNC or device path | refused on Windows — see below |

A name containing a path separator is taken as a path; a bare name is looked up across `PATH`,
skipping any entry that is not itself fully qualified.

**A relative path is refused**, the drive-relative `C:wslc.exe` and the root-relative
`\wslc.exe` included. `wip.yml` travels with the project, so a relative command would be
resolved against whatever directory you happened to run wip from — which would let a `wip.yml`
in a repository you had just cloned choose the binary wip executes, with your privileges.
Configure an absolute path, or a bare name to search for on `PATH`.

**A UNC or device path is refused on Windows** — `\\server\share\wslc.exe`, `\\?\C:\wslc.exe`
and the like. The same `wip.yml` reasoning applies, and it is easier to abuse than a relative
path: it needs no knowledge of where you cloned. A mapped network drive (`Z:\...`) is still
accepted, because it is indistinguishable from a local drive and has to exist on your machine
already.

Failure raises `CommandNotFoundException` listing everything it checked:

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

See [WSLC Not Found](WSLC-Not-Found).

Not every command needs `wslc`:

| Command | Without `wslc` |
|---|---|
| `init`, `config`, `help`, `manual` | work normally — they never look for it |
| `doctor` | keeps going and reports this as a `[FAIL]` line (the `wslc` check runs once `wip.yml` loads) |
| `version` | prints wip's own version and skips the `wslc` one |
| everything else | fails with the message above |

## Related

- [Global Options](Global-Options) — `--config`, `--env-file`
- [wip config](wip-config) — print the effective, resolved configuration
- [wip init](wip-init) — generate a starter file
