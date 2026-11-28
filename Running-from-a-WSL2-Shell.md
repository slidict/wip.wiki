# Running from a WSL2 Shell

`wip.exe` is a Windows program. You can type it from PowerShell or from a WSL2 shell, but either
way it runs on the Windows side and sees Windows paths. That decides where your project can live.

## The rule: keep the project on a Windows drive

Put the project on a Windows drive, such as `C:\src\myproject`. From a WSL2 shell that is
`/mnt/c/src/myproject`:

```bash
cd /mnt/c/src/myproject
wip.exe up -d
```

A project under your WSL home (`~/myproject`) reaches wip as a UNC path,
`\\wsl.localhost\<distro>\home\<you>\myproject` (or the older `\\wsl$\<distro>\…`). `wslc` resolves
a bind-mount source as a Windows path and, when that path doesn't work, mounts an **empty
directory** instead of failing — so the container starts without your files and nothing says why.

## What happens otherwise

wip reports a project on the WSL filesystem in three places.

**`wip up` and `wip run` warn**, then carry on:

```
wip: warning: this project is on the WSL filesystem (\\wsl.localhost\Ubuntu\home\me\myproject); wslc resolves bind-mount sources as Windows paths, so volumes: entries can mount empty instead of failing. Move the project onto the Windows filesystem (C:\src\myproject, say) if a container starts up without your files.
```

**`wip doctor` fails** the check:

```
[FAIL] Project is on the WSL filesystem (\\wsl.localhost\Ubuntu\home\me\myproject): wslc resolves a bind-mount source as a Windows path and mounts an empty directory rather than failing, so sync.source is refused and volumes: entries can mount empty. Move the project onto the Windows filesystem, e.g. C:\src\myproject
```

**Sync sources are refused.** [`sync.source`](Source-Sync) and a declared volume's
`volumes[].sync.source` must not be on the WSL filesystem. The error names the setting:

```
sync.source is on the WSL filesystem (\\wsl.localhost\Ubuntu\home\me\myproject), which wip will not hand to wslc: …
Move the project onto the Windows filesystem (C:\src\myproject, say) and run wip from there — …
```

Plain `volumes:` entries such as `.:/app` are passed to `wslc` as written, so only the warning
above flags them. A build context on the WSL filesystem still works: wip copies it to a Windows-side
cache first — see [Build Context Caching](Shadow-Build-Context).

## `WIP_WSL_PATH`

A diagnostic override for the sync-source refusal. It changes what a WSL-side `sync.source`,
`volumes[].sync.source` (and the security scan's pinned rules source) resolve to:

| Value | Effect |
|---|---|
| unset, or `refuse` | the default: refuse with the error above |
| `unc` | hand `wslc` the UNC path unchanged. Whether `wslc` can mount it has not been measured |
| `linux` | translate to the Linux path (`/home/me/myproject`), the old behaviour. `wslc` reads that as a Windows path, so expect an empty mount |
| anything else | `WIP_WSL_PATH must be one of refuse, unc, or linux — got ‘…’` |

It does **not** silence the `wip up`/`wip run` warning or the doctor `[FAIL]`, and it rewrites no
plain `volumes:` entry. For day-to-day use, move the project instead.

From a WSL2 shell, a Linux environment variable reaches `wip.exe` only if it is listed in `WSLENV`:

```bash
WIP_WSL_PATH=unc WSLENV=WIP_WSL_PATH wip.exe sync
```

## Related

- [Fixing a Slow Boot](Fixing-a-Slow-Boot)
- [Source Sync](Source-Sync)
- [wip doctor](wip-doctor)
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
