# 【プロジェクト名】— Claude Project Instructions

## プロジェクト概要

【このプロジェクトの概要を記載】

---

## ACE（Agentic Context Engineering）運用方針

### memoryの参照

セッション開始時に以下のファイルを読み込み、キーポイントをセッションに反映すること。

- `.claude/memory/strategies.json` — うまくいった実装パターン・設計判断
- `.claude/memory/domain_knowledge.json` — API仕様・制約・ドメイン知識
- `.claude/memory/failure_modes.json` — 失敗モードと回避策

### スコアリング基準

| 評価 | 変動 | 適用条件 |
|---|---|---|
| helpful | +1 | このセッションでキーポイントを活用してうまくいった |
| harmful | -3 | このキーポイントに従ったが問題が生じた |
| neutral | -1 | このセッションでは参照されなかった |

`score ≤ -5` のエントリは `/reflect` 実行時に自動削除する。

スコアリング基準を変更する場合は各JSONファイルの `scoring` フィールドと
このテーブルを**同時に**更新すること（`docs/scoring_design.md` 参照）。

### memoryのスコープ

memoryに蓄積するのは **このプロジェクトの実装・設計・運用に関する知見** のみ。
【プロジェクト固有の除外事項があればここに記載。例: 取り扱う業務データ・成果物などはmemoryに含めない】

### 更新タイミング

セッション終了後に `/reflect` を実行する。

---

## コーディング方針

【プロジェクト固有のコーディング方針を記載】
