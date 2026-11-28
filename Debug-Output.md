# Debug Output

`--debug` (or `WIP_DEBUG=1`) makes wip narrate what it's doing and how long each step took. It's
the main tool for answering "why is this slow?" — particularly for telling wip's own overhead apart
from time spent inside the container.

## Turning it on

```bash
wip rails c --debug
WIP_DEBUG=1 wip rails c
```

## What it prints

```console
$ wip rails c --debug
wip: [debug] running: wslc.exe exec -it -w /app -e RAILS_ENV=*** app bin/rails c
+ wslc.exe exec -it -w /app -e RAILS_ENV=*** app bin/rails c
...
wip: [debug] done in 4.32s: running: wslc.exe exec -it -w /app -e RAILS_ENV=*** app bin/rails c
```

| Line | Meaning |
|---|---|
| `wip: [debug] checking: …` | an existence probe (network, container, dependency) |
| `wip: [debug] running: …` | the command wip is about to run |
| `+ …` | the runner echoing the command as it spawns it |
| `wip: [debug] still running (…): …` | a periodic host resource snapshot |
| `wip: [debug] done in N.NNs: …` | that step finished |

Environment values are masked (`-e KEY=***`) so a debug paste doesn't leak credentials. Other flags
are printed verbatim — see [Secret Masking](Secret-Masking).

## Reading the timings

For long-running interactive commands (`rails console`), the `done in …` line only prints after you
**exit**. So it doesn't tell you how long startup took. What does: the timestamp of the `+ …` line.
Everything before it is wip's own setup; everything after is `wslc` and the container.

```
[wip parses config, probes containers]  ← wip overhead
+ wslc.exe exec …                       ← handoff
[image pull, container boot, app boot]  ← wslc + your app
```

If the `+` line appears instantly and you still wait two minutes, the time is not wip's.

## Resource snapshots

While a step is still running, wip takes a host snapshot every 5 seconds:

```console
wip: [debug] still running (mem 6.1G/15.6G | top: wslc(8842) mem 580MB, wip(9001) mem 72MB, pwsh(4001) mem 65MB): running: wslc.exe exec …
```

`mem` is used and total physical memory on Windows. `top` lists up to three host processes by
working set, with their memory use in MB. A metric can show `n/a` if it is unavailable.

Use the step timing to locate delays. The snapshot measures memory only, so diagnosing CPU
load, disk activity, or slow bind mounts requires other evidence. See [Fixing a Slow Boot](Fixing-a-Slow-Boot).

## Where snapshots go

By default, wip decides based on whether the command owns your terminal:

| Command | Destination |
|---|---|
| Interactive (`-it`) | a temp log file; the path is printed once |
| Non-interactive | inline on stderr |

```console
wip: [debug] command owns the terminal; streaming resource snapshots to <temporary directory>/wip-debug-<random>.log
```

wip uses the OS temporary directory selected by `Path.GetTempPath()`. Writing snapshots to a
file keeps them out of the interactive output. Override the destination with `--debug-log`:

```bash
wip rails c --debug --debug-log=-                     # force inline
wip rspec --debug --debug-log=./wip-debug.log      # force to a file
```

The file is opened in append mode, so repeated runs accumulate. See
[Global Options](Global-Options).

## Error hints

Independently of `--debug`, when a command fails wip inspects its output and prints a hint if it
recognizes the failure:

| Detected | Hint page |
|---|---|
| `pull access denied`, `insufficient_scope`, `authorization failed` | [Registry Authentication](Registry-Authentication) |
| `no matching manifest for linux/amd64\|arm64` | [Architecture Mismatch](Architecture-Mismatch) |
| `0x8007000e`, "too many mounted volumes" | [Volume Limit Reached](Volume-Limit-Reached) |
| `rsync: not found` and variants | [rsync Not Found](rsync-Not-Found) |

Hints require captured output. Interactive children inherit the console and their output does
not pass through wip.

## Related

- [Global Options](Global-Options)
- [Fixing a Slow Boot](Fixing-a-Slow-Boot)
- [Reporting Issues](Reporting-Issues) — `WIP_DEBUG=1` output is the single most useful attachment
