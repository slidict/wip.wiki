# Roadmap

> README の Roadmap 節を転載しつつ、進捗が更新されたらここを都度メンテする前提のページ。

## Outline

- 現状のカバー範囲（dipの主要機能とのパリティ状況）
- 優先順位付きの計画
  1. `wip provision` — bootstrap一発コマンド（build → up deps → install → migrate/seed）
  2. Config file merging — `wip.yml` + `wip.override.yml` 等のレイヤ化、`wip config --resolved`
  3. bind mount起動時間の改善 — host-side file watching, 双方向sync、`wslc`側改善の追従
- `compose-native` の継続拡張方針（`wslc`純正Compose対応までの暫定という位置づけ）
- 明示的にスコープ外のもの
  - 常駐デーモン/サービス
  - GUI
  - PowerShell特化チューニング
  - レジストリAPI/マニフェストの直接パース
  - self-update
  - プラグイン機構
- 破壊的変更をしない方針の説明（`container`/`network`/`commands`/`dependencies`/`compose`の形は維持）
- 進捗トラッキング
  - 関連Issue/PRへのリンク運用ルール（このページからGitHub Projectsやマイルストーンへリンクする想定）
