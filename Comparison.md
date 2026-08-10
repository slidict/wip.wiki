# Comparison

> Explains "why wip" via comparison tables against other tools — the "Alternatives" / "vs X" page
> pattern many OSS wikis have.

## Outline

- `wip` vs. `dip`
  - Shared ground (`interaction:`/`commands:`, a single verb hiding run/exec, `.env`, sidecars)
  - Differences (targets WSLC/`wslc`; `wip provision` not implemented yet)
- `wip` vs. plain `docker compose` / driving `wslc` directly
  - What consolidating into `wip.yml` buys you (argument-array safety, `.env`/`.dockerignore` support, sync)
- `mode: compose` vs. `mode: compose-native` comparison table (cross-links to Configuration Reference)
- Third-party compose-for-wslc tools
  - `bacarndiaye/wslc-compose` (Python)
  - `inuyume/wslc-compose` (Go)
  - Why wip deliberately doesn't pick a winner
- Related upstream work
  - [microsoft/WSL#40948](https://github.com/microsoft/WSL/issues/40948) (tracking native Compose support in wslc)
