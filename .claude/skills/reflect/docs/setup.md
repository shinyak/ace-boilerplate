# 新プロジェクトへの導入手順

## 1. `.claude/` ディレクトリをコピーする

```bash
cp -r /path/to/ace-boilerplate/.claude /path/to/your-project/
```

memory/ は空エントリの状態になっているので、そのままプロジェクト固有の知見を蓄積し始められる。

## 2. CLAUDE.md をカスタマイズする

`.claude/CLAUDE.md` の `【】` 箇所を書き換える：

| 箇所 | 内容 |
|---|---|
| `【プロジェクト名】` | プロジェクト名 |
| `【このプロジェクトの概要を記載】` | 1〜3行の概要 |
| `【プロジェクト固有の除外事項があれば〜】` | memoryに含めないデータの種類（任意） |
| `【プロジェクト固有のコーディング方針を記載】` | 言語・フレームワーク・規約など（任意） |

## 3. Claude Code でプロジェクトを開く

次回セッション開始時から `.claude/CLAUDE.md` が読み込まれ、
memoryの参照指示が有効になる。

## 4. 作業後に `/reflect` を実行する

Claude Code のチャットで `/reflect` と入力する。
Claudeが今セッションの知見を `memory/*.json` に統合する。

**実行タイミング**: タスクが一区切りついたとき、`/clear` や終了の前。
詳細は `docs/README.md` の「運用方法」を参照。

## 5. git管理の指針

### コミット推奨

- `.claude/skills/reflect/` — スキル本体・ドキュメント
- `.claude/memory/*.json` — **コミット推奨**

memoryファイルをコミットすることで、チーム全員がACEの学習結果を共有できる。
`last_updated` とスコアが `/reflect` のたびに変わるが、これはACEの学習過程そのもの。

### `.gitignore` サンプル

```gitignore
# Claude Code 個人設定
.claude/settings.local.json
```

## スコアリング基準の変更

デフォルト（プロジェクト固有向け）から変更したい場合は `docs/scoring_design.md` を参照。
変更時は **JSON の `scoring` フィールドと `CLAUDE.md` のスコアリング表を同時に更新**すること。
