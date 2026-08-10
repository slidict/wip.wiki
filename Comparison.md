# Comparison

> 「なぜ wip か」を他ツールとの比較表で説明するページ。多くのOSSのWikiにある "Alternatives" / "vs X" ページに相当。

## Outline

- `wip` vs `dip`
  - 共通点（`interaction:`/`commands:`, run/execの単一verb化, `.env`, サイドカー）
  - 相違点（対象がWSLC/`wslc`である点、`wip provision`が未実装である点）
- `wip` vs 素の `docker compose` / `wslc` 直接操作
  - `wip.yml` に集約するメリット（引数配列化、`.env`/`.dockerignore`対応、sync）
- `mode: compose` vs `mode: compose-native` の比較表（再掲、Configuration Referenceとも相互リンク）
- サードパーティ compose-for-wslc ツール一覧
  - `bacarndiaye/wslc-compose`（Python）
  - `inuyume/wslc-compose`（Go）
  - 「wipは勝者を選ばない」という方針の説明
- 関連する upstream の動き
  - [microsoft/WSL#40948](https://github.com/microsoft/WSL/issues/40948)（wslc純正Compose対応のトラッキング）
