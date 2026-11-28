# Restart Policies

`restart:` records what should happen when a container exits. `wslc` has no restart policy of its
own, so the value is inert until something acts on it — and the only thing that does is
[`wip up --watch`](wip-up).

## Declaring it

```yaml
# mode: container — wip.yml
container: app
network: app-tier
dependencies:
  app:
    image: myapp:dev
    restart: unless-stopped
    ports:
      - "3000:3000"
  worker:
    image: myapp:dev
    command: bundle exec sidekiq
    restart: on-failure:5
  postgres:
    image: postgres:16
    restart: always
    env:
      POSTGRES_PASSWORD: password
  mailcatcher:
    image: sj26/mailcatcher
    # no restart: → never auto-restarted
```

```yaml
# compose.yml, under mode: compose-native
services:
  worker:
    image: myapp:dev
    command: bundle exec sidekiq
    restart: always
```

## Accepted values

| Value | `--watch` restarts an exited container? |
|---|---|
| `no` (default) | no |
| `always` | yes |
| `unless-stopped` | yes |
| `on-failure` | yes |
| `on-failure:MAX_RETRIES` | yes |
| anything else | no |

Matching is exact — a typo like `always-restart` stays inert rather than accidentally matching via
a prefix check. `on-failure` accepts an optional numeric suffix (`on-failure:3`); the number is
accepted but not currently enforced as a retry cap.

### `restart: no` and YAML

An unquoted `no` parses as the boolean `false` in YAML, not the string `"no"`. wip normalizes
`false`, `null`, and `""` to `"no"` in both `wip.yml` and `compose.yml`, so all of these are
equivalent:

```yaml
restart: no
restart: "no"
restart:
# (key omitted entirely)
```

### compose.yml values are not policed

The compose parser accepts any `restart:` value as-is, including ones outside
`always`/`unless-stopped`/`on-failure[:N]`. A `compose.yml` predates wip and is read by other
tools; rejecting a valid Compose value would break projects that work today. `wip up --watch`
simply doesn't act on values it doesn't recognize.

## How `wip up --watch` acts on it

```console
$ wip up --watch
wip: creating network 'app-tier'
wip: dependency 'postgres' not found, creating it
wip: dependency 'worker' not found, creating it
wip: container 'app' not found, creating it
wip: watching app, worker, postgres, mailcatcher for exited restart: containers every 5s (running detached; Ctrl-C to stop)
```

Each tick, for every dependency (the primary container included):

1. read its `restart:` — skip unless it's one of the restarting values
2. probe its current state via `wslc list --all --filter name=… --format json`
3. if the container state is `exited`, run `wslc start <name>`

```console
wip: 'worker' has exited, restarting it (restart: on-failure:5)
```

`--interval N` sets the poll period (default `5` seconds):

```bash
wip up --watch --interval 10
```

A non-positive value is rejected *before* anything is started:

```
--interval must be a positive number
```

## Known limitations

These follow directly from polling, and are worth knowing before you rely on it:

- **Status-based, not event-based.** Each tick asks "is it exited right now?", not "did it just
  exit?" A container that crashes and is restarted by something else between ticks is invisible.
- **Exit codes are not read.** All three restarting values behave identically — an exited
  container is restarted regardless of exit status, unlike real `on-failure`, which skips a clean
  (zero) exit. Reading the code would need a heavier call this loop doesn't make. If a worker
  exits `0` on purpose when it finishes, `--watch` will restart it forever — use `restart: no` (or
  omit it) for anything meant to exit cleanly.
- **Races with manual `stop`/`down`.** The loop can't tell "crashed on its own" from "you ran
  `wip stop` in another terminal", so it may restart what you just stopped. `Ctrl-C` the watch
  loop first, then run `wip stop` / `wip down`.
- **Foreground only.** It's a loop in your terminal, not a daemon. Closing the terminal stops
  supervision. See [Concepts](Concepts#design-stance).
- **`--watch` implies `-d`.** The primary container can't hold an attached TTY and be polled on the
  same thread, so it always runs detached under `--watch`, whether or not you passed `-d`. To view
  its output, run `wip logs -f` (or `wslc logs -f app`) in a second terminal.
- **Not available under `mode: compose`.** wip never parses a service list there, so there's
  nothing to poll:
  ```
  `wip up --watch` is not supported under mode: compose (wip never parses a compose.yml
  service list in that mode, so there is nothing to poll)
  ```
  Use whatever restart support your compose tool offers.
- **`deleted` is not `exited`.** A removed container needs a fresh `wip up` to be
  recreated; `--watch` will never bring it back.

## Debugging "it never restarts"

Run the loop with `--debug` to see the raw JSON from `wslc list`. WSLC 2.9.10 introduced
`Names` and string states:

```console
$ wip up --watch --debug
wip: [debug] 'worker': {"Names":"worker","State":"exited"}
```

wip also reads numeric states from older WSLC output. Only `exited` (formerly `3`) triggers
a restart.

Checklist:

1. Is `restart:` an exact match for `always` / `unless-stopped` / `on-failure[:N]`? Typos are
   silently inert.
2. Did you quote `restart: "no"` when you meant something else? Unquoted `no` is a YAML boolean.
3. Does WSLC report `exited`? A `deleted` container needs a fresh `wip up`.
4. Is the loop still running? It's a foreground process.

## Should you use this?

`wip up --watch` is a development convenience for when a sidecar occasionally dies and you'd rather
not notice. It is not a production supervisor: there is no daemon, no backoff, no exit-code
awareness, and no logging beyond your terminal. For anything that must stay up unattended, use a
real process supervisor on the host.

## Related

- [wip up](wip-up)
- [Dependencies](Dependencies)
