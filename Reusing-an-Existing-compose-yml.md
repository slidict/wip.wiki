# Reusing an Existing compose.yml

You have a working `compose.yml` and don't want to duplicate it into `wip.yml`. There are two ways
to reuse it, and the choice is really about whether you want to install an external binary.

## Start with `compose-native`

Start with [`mode: compose-native`](Compose-Native-Mode) (no external binary required), and fall
back to [`mode: compose`](Compose-Mode) only if your file needs something outside the supported
subset. See [Choosing a Mode](Choosing-a-Mode#what-changes-between-the-modes) for the full
side-by-side comparison.

### 1. Point `wip.yml` at your primary service

```yaml
# wip.yml
version: 1
mode: compose-native

compose:
  service: app       # which service is "the app"
  project: myapp     # optional; also names the network
```

### 2. Validate with `wip doctor` and `wip config`

```bash
wip doctor
```

`wip doctor` parses the file and reports the first unsupported key if there is one:

```console
[OK]   Found compose file /home/me/app/compose.yml
[FAIL] compose.yml: services.app has unsupported key(s): deploy
```

If it parses, confirm what wip resolved with `wip config`:

```console
[OK] Parsed compose file
```

```bash
wip config
```

If `wip doctor` flags an unsupported key, check [Compose File Support](Compose-File-Support) for
supported keys, accepted-but-ignored keys, and workarounds (and
[Compose Depends On](Compose-Depends-On) / [Compose Profiles](Compose-Profiles) for `depends_on`
conditions and profiles). If your file relies on features outside the subset, continue to the
fallback below.

### 3. Fall back to `mode: compose` if needed

Install a compose-for-`wslc` tool ([candidates](Third-Party-Compose-Tools)), then:

```yaml
version: 1
mode: compose

compose:
  service: app
  command: wslc-compose     # the binary you installed
  file: compose.yml         # optional
  project: myapp            # optional
```

```bash
wip doctor       # confirms the binary resolves and responds to `version`
```

Then accept the constraints on that page: exec-only interactions, `wip run` falling back to
`exec`, no `--watch`.

## Keeping both files honest

Whichever mode you pick, `compose.yml` stays the source of truth for services and `wip.yml` stays
the source of truth for *your commands*:

```yaml
# wip.yml
version: 1
mode: compose-native
compose:
  service: app

interaction:
  rails:
    command: bin/rails
    interactive: true
  rspec:
    command: bundle exec rspec
  console:
    command: bin/rails console
    interactive: true
```

Nothing about the services is duplicated. Other tooling (CI, a teammate on plain Docker) keeps
using `compose.yml` unchanged.

## Adding sync to a compose project

Under **compose-native**, sync behaves exactly like container mode — wip rewrites the primary
service's mounts for you:

```yaml
sync:
  exclude: [".git", "tmp/", "node_modules/"]
```

Under **`mode: compose`**, wip rewrites nothing. Your compose service must declare the volume
itself:

```yaml
# compose.yml
services:
  app:
    volumes:
      - app-src:/app
volumes:
  app-src:
```

```yaml
# wip.yml
sync:
  volume: app-src
  target: /app
  mode: run
  build:
    dockerfile: |
      FROM alpine:latest
      RUN apk add --no-cache rsync
```

See [Sync Modes](Sync-Modes).

## Related

- [Compose Native Mode](Compose-Native-Mode)
- [Compose Mode](Compose-Mode)
- [Compose File Support](Compose-File-Support)
- [wip vs docker compose](wip-vs-docker-compose)
