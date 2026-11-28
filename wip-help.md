# wip help

Prints the same text as `--help`, or asks a local AI server how to do something in plain language.

```
wip help
wip help --ai [--url URL] [--allow-remote-ai] [--no-cache] [QUESTION...]
```

## Plain usage

`wip help` alone prints exactly what `wip --help` prints. It's generated from the same command
tree at run time rather than a copy kept in sync by hand, so the two can never drift apart:

```console
$ wip help
Description:
  A developer-friendly CLI wrapper for Microsoft WSLC.

Usage:
  wip [command] [options]
```

Run `wip --help` (also `-h` or `-?`) for the full command tree and global options.
For a subcommand’s flags, run its own help:

```bash
wip up --help
wip sync --help
```

## Flags

### `--ai [--url URL] [--allow-remote-ai] [--no-cache] [QUESTION...]`

Skips printing `--help` and instead sends your question, together with the `wip help` text above
as grounding context, to a local AI server — the same [Ollama](https://ollama.com) /
[LM Studio](https://lmstudio.ai) / any-OpenAI-compatible-server setup that
[`wip init --ai`](wip-init) uses, through the same `LocalAiProvider`. Everything on
[AI-Assisted Initialization](AI-Assisted-Initialization) about configuring `WIP_AI_BASE_URL` /
`WIP_AI_MODEL`, model auto-discovery, and troubleshooting applies here unchanged — this page only
covers what's specific to `help`.

`--url URL` overrides `WIP_AI_BASE_URL` for that one run, exactly like `wip doctor --url` and
`wip init --ai --url`:

```bash
wip help --ai --url http://localhost:1234/v1 how do I keep syncing files while I work
```

The question can be given inline as trailing words — no quoting needed:

```console
$ wip help --ai how do I restart a dependency automatically when it crashes
wip: asking llama3.1 at http://localhost:11434/v1
Set `restart: unless-stopped` (or `always`) on that dependency in wip.yml, then run
`wip up --watch`. wip polls every --interval seconds (default 5) and restarts any
dependency that has exited and whose restart: policy allows it. See "Auto Restarting
Containers" and "Restart Policies" on the wiki for the full behavior.
```

Omit the question and wip prompts for one interactively instead — the same blank-line-terminated
convention as `wip init --ai`, since a question can span more than one line too:

```console
$ wip help --ai
Ask wip how to do something, then press Enter twice (once after your question,
once more on a blank line) to finish:
What's the difference between wip stop and wip down?

wip: asking llama3.1 at http://localhost:11434/v1
`wip stop` stops the configured container and its dependencies but leaves them in place, so
`wip up` afterward just starts them again. `wip down` stops them and removes them, so the next
`wip up` recreates them from scratch. Prefer `stop` when you just want to pause; `down` when you
want a clean slate or are done with the project for now.
```

**The answer is generated text, not a lookup.** It's grounded in the reference above and instructed
to say so rather than guess when something isn't covered, but a small local model can still misread
its own reference material — verify anything it tells you to run, the same caution
[AI-Assisted Initialization](AI-Assisted-Initialization) gives for a generated `wip.yml`.

### `--allow-remote-ai`

With `--ai`, explicitly allow a non-loopback AI server. Using this flag without `--ai` fails.
See [AI-Assisted Initialization](AI-Assisted-Initialization).

### `--no-cache`

Skips the downloaded manual cache (see [`wip manual`](wip-manual)) and fetches the wiki page(s)
relevant to this one question live instead, even if `wip manual` has already been run:

```bash
wip help --ai --no-cache how do I disable the build cache
```

Use it when the wiki has changed since your last `wip manual` run and you want this answer
grounded in the current pages rather than a possibly-stale local copy. Without a downloaded
cache at all, `--no-cache` makes no difference — `wip help --ai` already fetches live in that
case.

### `--url` without `--ai`

```console
$ wip help --url http://localhost:1234/v1
wip: --url requires --ai
```

### `--no-cache` without `--ai`

```console
$ wip help --no-cache
wip: --no-cache requires --ai
```

### A question without `--ai`

```console
$ wip help how do I sync files
wip: a question requires --ai
```

These usage errors fail before touching the network or reading `wip.yml` — same as `wip init --template x
--ai` rejecting the combination up front.

## What gets sent

Every prompt includes the `wip --help` text (command names, one-line descriptions, global
options) as before, plus — when available — an excerpt of the wiki manual relevant to your
question:

- **A downloaded cache** (`wip manual` was run) is searched first: the question's keywords are
  matched against every cached page, and the top few pages are included, trimmed to a size
  budget so a small local model's context window isn't overrun. `wip: manual: cached` is logged.
- **No cache, but the network is reachable**: the same keyword matching runs against the wiki's
  page index first, and only the page(s) that look relevant are fetched live — not the whole
  wiki. `wip: manual: live` is logged.
- **Neither** (offline, and nothing downloaded): the question is answered from the `--help` text
  alone, same as before `wip manual` existed. `wip: manual: unavailable` is logged.

No project files, no `wip.yml`, no environment variables are ever sent — a smaller, static
payload compared to what [`wip init --ai`](wip-init) sends. There's also nothing to confirm or
save afterward; `wip help --ai` only ever prints an answer.

## Related

- [wip manual](wip-manual) — downloads the wiki so this command's answers can be grounded in it
- [wip doctor](wip-doctor) — `--url`, and the local AI availability check both commands share
- [wip init](wip-init) — `--ai`, the other command that talks to a local AI server
- [AI-Assisted Initialization](AI-Assisted-Initialization) — server setup, model auto-discovery,
  troubleshooting (`/v1`, ambiguous models, timeouts) — all of it applies to `wip help --ai` too
- [CLI Command Reference](CLI-Command-Reference)
