# wip shell

Opens an interactive shell in the primary container.

```
wip shell
```

Watch `wip shell` change the host prompt to `container$`, run a command inside the container, and return to the host with `exit`.

![wip shell entering and leaving the container](https://raw.githubusercontent.com/slidict/wip/main/docs/tapes/wip-shell.gif)

## Resolution order

1. **If `interaction.shell` is defined in `wip.yml`, it wins** — `wip shell` runs your entry
   verbatim, exactly as `wip dispatch shell` would.
2. Otherwise, try `bash` via `wslc exec -it`.
3. If that exits non-zero, try `sh`.

The `bash` → `sh` fallback covers Alpine-based images, which typically ship only `sh`.

## Customizing it

```yaml
interaction:
  shell:
    command: zsh
    interactive: true
```

Or with a different working directory / user:

```yaml
interaction:
  shell:
    command: bash -l
    workdir: /app
    user: "1000:1000"
    interactive: true
```

Since your entry replaces the built-in behavior entirely, the `bash` → `sh` fallback no longer
applies — you're naming the shell yourself.

## Requires a running container

`wip shell` is an `exec`, so the container must be up:

```bash
wip up -d
wip shell
```

For a shell in a fresh container instead:

```bash
wip run bash
```

## Interactive behavior

When the shell uses a terminal, the child inherits wip’s console streams. WSLC or the Compose
tool handles terminal behavior and resizing. Error hints require captured output.

Redirecting standard input or output disables terminal allocation for the default shell. See
[TTY Allocation](TTY-Allocation).

## Under compose mode

Bridged, with the same fallback:

```
<compose command> -f FILE [-p PROJECT] exec <compose.service> bash
<compose command> -f FILE [-p PROJECT] exec <compose.service> sh
```

## Related

- [wip exec](wip-exec)
- [wip run](wip-run)
- [TTY Allocation](TTY-Allocation)
- [Interactions](Interactions)
