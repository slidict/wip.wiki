# Secret Masking

wip masks secret-looking values in two places: `wip config` output, and `--debug` command logs.
Neither is encryption — they exist so that pasting output into an issue or a chat doesn't leak
credentials.

## In `wip config`

Two rules, applied to the whole printed config.

**1. Every `env` value of a container is redacted.** Under `dependencies.<name>.env` and
`commands.<name>.env` (`interaction:` is printed as `commands:`), every value becomes
`[REDACTED]`, whatever the key is called — a variable name is not a reliable sign of what it holds.
Under compose-native, `dependencies:` is built from `compose.yml`'s services, so their
`environment:` is covered too.

```console
$ wip config
dependencies:
  development.mysql:
    env:
      MYSQL_ROOT_PASSWORD: "[REDACTED]"
      MYSQL_DATABASE: "[REDACTED]"
```

**2. Everywhere else, keys matching a pattern are redacted.** The value of any key matching this
regex, case-insensitively and anywhere in the key name, becomes `[REDACTED]` (a whole nested
mapping or list included):

```
token|password|secret|credential|auth|passphrase|pwd|connection[_-]?string|database[_-]?url|dsn|cookie|session|(?:api|access|private|ssh|encryption|signing)[_-]?key
```

`API_KEY`, `SSH_KEY` and `DATABASE_URL` match; `public_key` and `MYSQL_DATABASE` don't. Keys and
structure are always kept, so the output stays readable.

### What it misses

Outside `env`, the rule looks at key names only. A secret inside a value under an innocent key is
printed as-is — for example a password in a `command:`, an `image:` reference, or a `volumes:` path.
Read the output before pasting it.

## In `--debug` output

Every logged command masks the value of these options, whatever the key name:

| Option | Separate form | `=` form |
|---|---|---|
| `-e` | `-e KEY=value` → `-e KEY=***` | — |
| `--env` | `--env KEY=value` → `--env KEY=***` | `--env=KEY=value` → `--env=***` |
| `--build-arg` | `--build-arg KEY=value` → `--build-arg KEY=***` | `--build-arg=…` → `--build-arg=***` |
| `--secret` | `--secret id=…` → `--secret id=***` | `--secret=…` → `--secret=***` |

```console
$ wip rails c --debug
wip: [debug] running: wslc.exe exec -it -w /app -e RAILS_ENV=*** -e DATABASE_URL=*** app bin/rails c
```

Other flags (`-v`, `-p`, `-u`) and positional arguments are printed verbatim, so a credential
embedded in a volume path or a URL argument would still show.

## What is not protected

- **`wip.yml` on disk** is a plain file. Committing secrets there commits them.
- **The container's environment.** Anything you pass reaches the process; `wslc exec … env` shows it.
- **Shell history**, if you pass secrets as CLI arguments to an interaction.
- **The `.env` file**, unless it's gitignored.

## Recommended handling

1. Keep real secrets in `.env`, not `wip.yml`.
2. Make sure `.env` is ignored:
   ```bash
   echo '.env' >> .gitignore
   git check-ignore .env
   ```
3. Reference them from `wip.yml` only by name (they're merged in automatically — see
   [Env Files](Env-Files)).
4. For anything genuinely sensitive, prefer your runtime environment or a secret manager over a
   file in the repo at all.

## Related

- [Env Files](Env-Files)
- [wip config](wip-config)
- [Debug Output](Debug-Output)
- [Reporting Issues](Reporting-Issues) — what's safe to attach to a bug report
