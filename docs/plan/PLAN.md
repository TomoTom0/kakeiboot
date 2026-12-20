# kakeiboot Phase Plan

## 目的

レシートを撮影し、MCP クライアント経由で読み取って記録する家計簿 webapp。手入力を排除することが中核であり、利用者は本人・家族・知人。prod は実運用中である。

## Phase 一覧

プロジェクト自身の文書に Phase の定義は無いため、以下の Phase 分けは本計画における再構成である。

| Phase | 内容 | 種別 |
|---|---|---|
| 1 | 初期実装（v0.1.0 の機能一式） | 再構成 |
| 2 | 実運用と継続改善 | 再構成 |

## 現在の Phase

Phase 2（実運用と継続改善）。

prod は systemd で稼働し、外部公開済みである。初期実装（Phase 1）は v0.1.0 として完了している。

## 現在の Phase の完了条件

Phase 2 は運用段階であり、終了を定める完了条件はプロジェクト文書に記録されていない。運用が続く限り継続する段階として扱う。

## 次の Phase への残件

- 記録上の follow-up は1件のみ：gt430 の backup unit の system 側への切り替え（follow-up PR が必要）。
- 機能面の未完はプロジェクト文書に記録されていない。

## 根拠（参照したプロジェクト文書）

- `README.md`（目的・利用形態）
- `docs/changelog/v0.1.0.md`（Phase 1 の範囲）
- `docs/changelog/unreleased.md`
- `docs/ops/ops_deploy.md`（prod の運用形態）
- `docs/spec/`（spec_auth.md、spec_data-model.md、spec_mcp-tools.md）
