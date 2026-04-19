# スコアリング設計ノート

## プロジェクト固有メモリ向け（デフォルト）

セッションのドメインが一貫しているため、参照されないエントリは比較的早く腐らせてよい。

| 評価 | 変動 |
|---|---|
| helpful | +1 |
| harmful | -3 |
| neutral | -1 |
| prune_threshold | -5 |

未使用エントリは5セッションで自然消滅。harmful×2で即削除。

---

## プロジェクト横断メモリ向け

セッションのドメインが分散するため、「参照されなかった = 不要」が成立しにくい。
neutral の蓄積は記録しつつ、腐敗は緩やかにする。

| 評価 | 変動 |
|---|---|
| helpful | +3 |
| harmful | -9 |
| neutral | -1 |
| prune_threshold | -15 |

- 未使用エントリは15セッションで自然消滅
- helpful後にharmful×2で削除（3 - 9 - 9 = -15）
- helpful : harmful の比率は固有メモリと同じ（1:3）

score の低い順に上位N件だけ保持する運用とも相性が良い。

---

## プロファイルの切り替え手順

スコアリング基準を変更する場合、**2箇所を同期して更新する**必要がある：

1. **各JSONファイルの `scoring` フィールド**
   - `.claude/memory/strategies.json`
   - `.claude/memory/domain_knowledge.json`
   - `.claude/memory/failure_modes.json`

2. **`.claude/CLAUDE.md` の「スコアリング基準」表**
   - セッション開始時にClaudeが参照する値。JSONと乖離すると判断がブレる。

どちらか片方だけ更新するとエントリ評価が不整合になるため、**必ずセットで変更**すること。
