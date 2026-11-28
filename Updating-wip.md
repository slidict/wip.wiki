# Updating wip

## How to update

Use the same channel you installed with:

```powershell
winget upgrade --id Slidict.Wip --exact
scoop update wip
```

For a manual install, download the new `wip-<version>-win-x64.zip` from
[Releases](https://github.com/slidict/wip/releases) and replace `wip.exe`. Then confirm:

```powershell
wip version
```

## The update notice

When a newer release is known, every wip command prints this to stderr first:

```
*** WIP UPDATE AVAILABLE ***
  2.3.0 -> 2.4.0
  Update with WinGet (winget upgrade --id Slidict.Wip --exact), Scoop (scoop update wip), or your manual install's usual steps.
```

It is advisory only: the command you typed runs as normal, and its exit code is unchanged. The
notice is not affected by `--quiet`.

## The background check

wip learns about new releases by itself, without slowing the command you run:

- **At most once every 24 hours.** wip reads a local cache, `%LOCALAPPDATA%\wip\update.json`. Only
  when the last check is 24 hours old or more does it start a refresh.
- **In a detached process.** The refresh runs in a separate, windowless `wip.exe` process, so the
  command you typed never waits on the network. A lock file keeps two refreshes from running at once.
- **One request to api.github.com.** The refresh lists the WinGet manifest directory for
  `Slidict.Wip` (`api.github.com/repos/microsoft/winget-pkgs/contents/manifests/s/Slidict/Wip`), with
  a 3-second timeout and a `wip/<version>` User-Agent. Nothing about your project is sent.
- **Failures are silent.** Offline, a timeout or an unreadable cache never fail a command. A failed
  attempt is still recorded, so an offline machine does not retry on every run.

**There is no flag or environment variable to turn the check off today.** If outbound requests to
api.github.com are not allowed (in CI, say), the refresh just fails quietly and is retried a day
later.

## Related

- [wip version](wip-version)
- [Getting Started](Getting-Started) — installation
- [Using wip in CI](Using-wip-in-CI)
