---
name: reflect
description: ACEのReflection〜Curationフェーズを実行する。セッション終了後に振り返りを行い、得られた知見（成功パターン・失敗・フィードバック・ドメイン知識）を .claude/memory/ のJSONファイルにDelta Updateで統合する。「振り返って」「reflectして」「memoryを更新して」と言われたときに起動する。
disable-model-invocation: false
user-invocable: true
allowed-tools: Read Edit Write
---

# /reflect — 振り返り・コンテキスト更新

ACEのGeneration → Reflection → Curationサイクルのうち、
**Reflection〜Curation**フェーズを実行する。

**目的**: このリポジトリの実装・設計・運用に関して得られた知見を `.claude/memory/*.json` に統合し、
次のセッションでより良い判断ができるよう、コンテキストを育てる。

---

## メモリファイル

| ファイル | 対象知見 |
|---|---|
| `.claude/memory/strategies.json` | うまくいった実装パターン・設計判断 |
| `.claude/memory/domain_knowledge.json` | API仕様・ライブラリ制約・ドメイン知識 |
| `.claude/memory/failure_modes.json` | 失敗・ユーザからの修正指摘・誤った前提 |

## スコアリング

各JSONファイルの `scoring` フィールドに定義された値を使用する。
**SKILL.md側でスコア値をハードコードしない**（ファイルごとに異なるプロファイルを許容するため）。

`scoring.prune_threshold` 以下になったエントリは自動削除する。

## エントリIDルール

- strategies: `S-NNN`（例: S-001）
- domain_knowledge: `D-NNN`
- failure_modes: `F-NNN`
- 新規IDは **既存エントリの最大番号+1** で採番（削除されたIDは再利用しない）
- 新規エントリの初期スコアは `0`

---

## memoryに載せる / 載せないの判断基準

### 載せる（reference value for the future がある知見）

- 将来のセッションで**再利用可能**な実装パターン・設計判断
- API仕様・ライブラリ制約など、コードだけでは読み取れないドメイン知識
- ユーザから受けた**方針レベル**のフィードバック
- 同じ失敗を繰り返さないための**教訓と回避策**

### 載せない

- 「今日やった作業」のログ（活動記録）
- コードを読めば自明な事実（関数のシグネチャ、ファイル構成など）
- 一回限りの状況説明（「今回は〜だった」）
- 短期的なTODO・WIP情報
- ユーザの個人情報・認証情報

---

## 実行手順

### Step 1: Reflection（洞察の抽出）

今セッションを以下の観点で振り返り、**上記「載せる」基準を満たすもののみ**を候補として洗い出す：

- 成功した実装アプローチ
- ユーザからの方針レベルのフィードバック
- 失敗・ハマりどころと回避策
- 新たに得たドメイン知識

### Step 2: 各JSONファイルの読み込み

Readツールで3ファイルを読み込み、`scoring` フィールドの値を把握する。

### Step 3: 既存エントリのスコア更新（**全件を1件ずつ判定**）

各ファイルの**全エントリ**について、このセッションとの関連性を判定する。省略してはいけない。

| 判定 | 条件 |
|---|---|
| helpful | このセッションで該当する場面があり、エントリの知見を参照して判断や実装に活かした |
| harmful | エントリの知見に従ったが、間違い・問題が生じた |
| neutral | **上記のいずれにも該当しない**（参照されなかった・無関係だった） |

判定後、`scoring` フィールドの値に従って `score` を更新する（Editツール）。

### Step 4: プルーニング

`score ≤ scoring.prune_threshold` のエントリを `entries` 配列から削除する。

### Step 5: 新規エントリの追加と既存エントリのテキスト更新

Step 1 で抽出した知見を処理する：

- **既存エントリと重複しない**新知見 → 新規IDを採番して追加（score: 0）
- **既存エントリと意味的に重複**する → 追加しない。対象を helpful 評価に含める
- **既存エントリと同趣旨だが表現がより明確**な新版 → **既存エントリの `text` を更新**（scoreは helpful 評価を適用）

### Step 6: `last_updated` の更新

更新したファイルの `last_updated` を現在日付（`YYYY-MM-DD`形式）に更新する。

### Step 7: 完了報告

日本語で簡潔に報告：
- 各ファイルの helpful / harmful / neutral 件数
- 追加したエントリのID
- 削除したエントリのIDと内容の要約
