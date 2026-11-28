# wip vs docker compose

wip is not a Compose implementation and doesn't try to be. This page is about what wip adds *on
top of* driving `wslc` yourself, and how its `compose.yml` handling compares to the real thing.

## wip vs. driving `wslc` by hand

Without wip, a typical project command looks like:

```bash
wslc exec -it -w /app \
  -e RAILS_ENV=development \
  -e DATABASE_URL=postgres://db/app \
  app bin/rails console
```

With wip:

```bash
wip rails console
```

What you get beyond the shorter line — in addition to the features in
[Comparison](Comparison#at-a-glance) (`.env`, `.dockerignore`, `sync:`, sidecar orchestration,
healthchecks, and restart polling):

| | Benefit |
|---|---|
| **Argument-array safety** | Every value is passed as one literal argument — no shell re-interpretation of spaces, quotes, `;`, or `$(...)` in an env value or path |
| **Build-context caching** | A persistent Windows-side copy of a WSL-side context, incrementally updated — see [Build Context Caching](Shadow-Build-Context) |
| **Diagnostics** | `wip doctor`, `--debug` timings, resource snapshots, error hints |
| **One place for commands** | A fresh clone runs `wip rspec` without tribal knowledge |

## wip vs. real Docker Compose

For the full per-key matrix of what [`mode: compose-native`](Compose-Native-Mode) supports, see
[Compose File Support](Compose-File-Support). Where `compose-native` deliberately stops short of
real Docker Compose:

- **No scaling or orchestration extras:** `deploy` / `replicas`, `env_file`, `extends`, and
  `labels` are rejected at load time.
- **Short syntax only:** `ports` and `volumes` accept short-syntax strings, not long-syntax
  mappings.
- **Conditions and logs:** `depends_on` supports `service_started` and `service_healthy`, not
  `service_completed_successfully`; `wip logs` follows one service at a time.
- **Ignored sections and keys:** top-level sections outside `services:` (`networks:`, `volumes:`,
  `configs:`, `secrets:`, `x-*`) and per-service `tty`, `stdin_open`, `networks`, `cap_add`, and
  `dns` are accepted and ignored.

Anything else unsupported **inside a service** is a load-time error naming the key, rather than a
silent drop — so you find out at `wip doctor`, not three hours into debugging.

## Can I keep using both?

Yes, and it's a common setup: `compose.yml` stays the source of truth for services, `wip.yml` adds
your commands on top. Teammates on plain Docker keep using `docker compose` against the same file;
nothing about the services is duplicated.

```yaml
# wip.yml
version: 1
mode: compose-native
compose:
  service: app

interaction:
  rspec:
    command: bundle exec rspec
```

The constraint is that your `compose.yml` must stay within the supported subset for
`compose-native` to read it — or you use [`mode: compose`](Compose-Mode), which has no such limit
because it delegates.

## The honest summary

If you're on Docker, use Docker Compose — it's more complete, more mature, and wip has no Docker
backend. wip exists because WSLC has no equivalent, and the gaps around it (no `.dockerignore`,
no `.env`, no Compose, slow bind mounts) are real enough to need filling.

## Related

- [Comparison](Comparison)
- [Reusing an Existing compose.yml](Reusing-an-Existing-compose-yml)
- [Third Party Compose Tools](Third-Party-Compose-Tools)
