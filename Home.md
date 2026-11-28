# wip Wiki

`wip` is a native CLI that brings a [`dip`](https://github.com/bibendi/dip)-like workflow to
Microsoft WSLC. This wiki is where the deeper explanations, guides, and reference material that
don't fit in the [README](https://github.com/slidict/wip#quick-start) live.

> From v2, `wip` ships as a self-contained C# Native AOT binary (`wip.exe`) — no runtime to
> install. Through v1 it was a Ruby gem; that implementation still works but has no further
> updates planned. See [Ruby Implementation](Ruby-Implementation).

> Rule of thumb: the README is the fastest path to "get it running"; the wiki is for daily use,
> troubleshooting, and contributing. Every page here covers exactly one feature, so you can link
> a teammate straight at the thing they asked about.

## Start here

- [Getting Started](Getting-Started) — install through your first `wip up`
- [Choosing a Mode](Choosing-a-Mode) — the one decision you have to make before writing `wip.yml`
- [Concepts](Concepts) — what `wip` is, the three modes, and the design stance behind them
- [Glossary](Glossary) — primary container, sidecar, interaction, sync volume, build-context cache

## The three modes

| Mode | wip's role | Page |
|---|---|---|
| `container` (default) | wip declares and drives containers itself from `wip.yml` | [Container Mode](Container-Mode) |
| `compose-native` | wip parses your `compose.yml` and drives `wslc` directly | [Compose Native Mode](Compose-Native-Mode) |
| `compose` | wip is a thin bridge to a third-party compose-for-`wslc` binary | [Compose Mode](Compose-Mode) |

## Reference

- [Configuration Reference](Configuration-Reference) — every `wip.yml` key, one page per feature
- [CLI Command Reference](CLI-Command-Reference) — every command, one page each
- [Global Options](Global-Options) — `--config`, `--env-file`, `--debug`, `--debug-log`, `--quiet`
- [Configuration Errors](Configuration-Errors) — every `ConfigException` and what triggers it
- [Sandboxes](Sandboxes) — named sandbox containers and their declared storage

## Usage

- [Guides](Guides) — task-oriented how-tos
- [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — errors, diagnostics, frequently asked questions
- [Comparison](Comparison) — how `wip` relates to `dip`, `docker compose`, and other tools

## Contributing

- [Building from Source](Building-from-Source)
- [Developing wip](Developing-wip)
- [Releasing wip](Releasing-wip)

## Ruby Implementation (legacy)

wip's v1 Ruby gem, retired at v2 in favor of a C# Native AOT binary. No further updates planned.

- [Ruby Implementation](Ruby-Implementation) — status, install, and where the rest lives
- [Development](Development) — v1 dev setup, tests, and contributing
- [Architecture](Architecture) — how the v1 codebase was laid out
- [Testing and Linting](Testing-and-Linting) — v1's RSpec/RuboCop suite
- [Release Process](Release-Process) — how a v1 release was cut

## Related links

- [GitHub repository](https://github.com/slidict/wip)
- [Homepage](https://wslc-wip.slidict.com/)
- [RubyGems (v1, legacy)](https://rubygems.org/gems/wslc-wip)
- [CONTRIBUTING.md](https://github.com/slidict/wip/blob/main/CONTRIBUTING.md)
