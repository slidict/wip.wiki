# wip version

Prints wip's own version, then asks `wslc` for its version.

```
wip version
wip --version
```

Use `--version` at the root, without a subcommand.

```console
$ wip version
wip 1.1.3
wslc version 0.1.x
```

## Behavior

1. Prints `wip <VERSION>` — always, unconditionally.
2. Loads `wip.yml` and resolves `wslc.command`.
3. Runs `<resolved wslc> version`, whose output goes straight to your terminal.

## It degrades gracefully

If `wip.yml` is missing or invalid, or `wslc` cannot be resolved, wip prints its own version
and exits `0`:

```console
$ cd /tmp && wip version
wip 1.1.3
```

If the WSLC version command returns a nonzero status, wip returns that status.

## Uses

**Confirming an install or upgrade:**

```powershell
scoop update wip   # or winget upgrade Slidict.Wip, or re-download the zip
wip version
```

On the legacy v1 Ruby gem instead (see [Ruby Implementation](Ruby-Implementation)):

```bash
gem install wslc-wip
wip version
```

**Running from a source checkout:**

```powershell
dotnet run --project src/Wip.Cli/Wip.Cli.csproj -- version
```

**In a bug report** — always include this output; see [Reporting Issues](Reporting-Issues).

## Related

- [wip doctor](wip-doctor) — the full environment diagnosis, when `version` isn't enough
- [WSLC Not Found](WSLC-Not-Found) — if the second line never appears
- [Config File Discovery](Config-File-Discovery) — how `wslc.command` is resolved
