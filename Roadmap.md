# Roadmap

> Reproduces README's Roadmap section, intended to be kept up to date as progress lands.

## Outline

- Current coverage (parity status against dip's main features)
- Prioritized plan
  1. `wip provision` — a one-shot bootstrap command (build → up deps → install → migrate/seed)
  2. Config file merging — layering `wip.yml` + `wip.override.yml`, `wip config --resolved`
  3. Bind-mount boot-time improvements — host-side file watching, two-way sync, tracking `wslc`-side improvements
- Ongoing direction for `compose-native` (a stopgap until `wslc` ships native Compose support)
- Explicitly out of scope
  - A resident daemon/service
  - A GUI
  - PowerShell-specific tuning
  - Direct registry API/manifest parsing
  - Self-update
  - A plugin system
- No-breaking-changes commitment (the shape of `container`/`network`/`commands`/`dependencies`/`compose` stays stable)
- Tracking progress
  - How this page should link out to related issues/PRs, milestones, or GitHub Projects
