# wip logs

Shows container logs and follows new output by default.

```
wip logs [-f] [--no-follow] [SERVICE...]
```

For the Compose-mode log workflow described on this page, watch `wip logs -f` stream new lines until Ctrl-C stops it.

![wip logs following live output until Ctrl-C](https://raw.githubusercontent.com/slidict/wip/main/docs/tapes/wip-logs.gif)

## Availability

| Mode | Available | Services per invocation |
|---|---|---|
| `container` | ✔ | at most **one** |
| `compose-native` | ✔ | at most **one** |
| `compose` | ✔ | as many as your compose tool accepts |

## Container and compose-native modes

The default is `container:` in container mode and `compose.service` in compose-native mode.
You can pass a single container or service name to see its logs.

`wslc logs`, like `docker logs`, follows a single container — there's no multi-service aggregation
the way a real compose tool provides. So:

```bash
wip logs              # follows the configured container or service
wip logs worker       # follows the "worker" service
wip logs app worker   # error
```

```
`wip logs` outside mode: compose takes at most one SERVICE (wslc, unlike a real compose tool, only follows one container at a time)
```

Resulting invocation:

```
wslc logs [-f] <service>
```

To watch several at once, run one `wip logs` per terminal — or use [`mode: compose`](Compose-Mode),
where the external tool aggregates.

## Compose mode: full pass-through

```
<compose command> -f FILE [-p PROJECT] logs [-f] [SERVICE…]
```

Every service name you pass is forwarded, so multi-service following works exactly as your compose
tool implements it.

## Flags

### `-f` / `--follow`

**On by default.** `wip logs` follows; pass `--no-follow` to print what's there and exit:

```bash
wip logs --no-follow
wip logs --no-follow worker
```

If you pass both flags, `--no-follow` takes precedence.

## Stopping

Press Ctrl-C to stop following. wip returns the underlying tool’s exit status.

## Related

- [Compose Native Mode](Compose-Native-Mode)
- [Compose Mode](Compose-Mode)
- [Debug Output](Debug-Output) — for wip's own timing, rather than container output
