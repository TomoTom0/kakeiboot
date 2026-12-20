# kakeiboot Phase Plan

## 目的

レシートを撮影し、MCP クライアント経由で読み取って記録する家計簿 webapp。手入力を排除することが中核であり、利用者は本人・家族・知人。prod は実運用中である。

## Phase 管理について

この文書は全 Phase（完了済み・進行中・未着手）を管理する場所である。プロジェクト自身の文書に Phase の定義は無いため、以下の Phase 分けは本計画における再構成である。各 Phase に状態・完了条件・根拠（完了時）または残件（未完了時）を記録する。

## Phase 1（再構成）: 初期実装（v0.1.0 の機能一式）

- 状態: 完了
- 完了条件: レシート記録・閲覧・修正・カテゴリ管理・共有・export/import・パスキー認証が実装され、v0.1.0 として確定すること
- 根拠: docs/changelog/v0.1.0.md が「changelog 導入時点で実装済みの機能」を初版として確定し、上記機能が実装済みとして列挙されている

## Phase 2（再構成）: 実運用と継続改善

- 状態: 進行中
- 完了条件: 運用段階であり、終了を定める完了条件はプロジェクト文書に記録されていない。運用が続く限り継続する段階として扱う
- 根拠（現在地）: docs/ops/ops_deploy.md によれば prod は systemd service が active・enabled で、外部公開 URL（kakeiboot.scioj.com）を持つ実運用環境である。changelog 制度の導入（PR #23）は dev に取り込み済み（merge commit f37f305）
- 残件:
  - gt430 の backup unit がまだ user unit のままで、host 変換後に system 側へ切り替える follow-up PR が必要（docs/ops/ops_deploy.md 記載）
  - 機能面の未完項目はプロジェクト文書に記録されていない

## 根拠（参照したプロジェクト文書）

- README.md（目的・利用形態）
- CLAUDE.md（操作・閲覧の主経路は MCP 経由）
- docs/changelog/v0.1.0.md（Phase 1 の範囲と完了）
- docs/ops/ops_deploy.md（prod の運用形態と follow-up）
