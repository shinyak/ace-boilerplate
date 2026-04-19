# reflect スキル — ACE運用ガイド

## ACEとは

**Agentic Context Engineering（ACE）** は、ファインチューニングではなく
**コンテキストの継続的な進化**によってAIの判断精度を高める運用手法。

セッションを重ねるごとに知見をmemoryに蓄積し、次のセッションで活かす。

## サイクル

```
[Generation]  実装・設計・デバッグを行う
      ↓
[Reflection]  /reflect で振り返り → 知見を抽出
      ↓
[Curation]    memory/*.json をDelta Update（スコア更新・プルーニング・新規追加）
      ↓
      次セッションへ引き継ぎ
```

## ファイル構成

```
.claude/
├── CLAUDE.md                  # Offline Context（プロジェクトの決定事項）
├── memory/
│   ├── strategies.json        # うまくいった実装パターン・設計判断
│   ├── domain_knowledge.json  # API仕様・制約・ドメイン知識
│   └── failure_modes.json     # 失敗モードと回避策
└── skills/reflect/
    ├── SKILL.md               # /reflect スキル本体
    └── docs/
        ├── README.md          # 本ファイル
        ├── setup.md           # 新プロジェクト導入手順
        └── scoring_design.md  # スコアリング設計ノート
```

## セットアップ

→ `docs/setup.md` を参照。

## 運用方法

### `/reflect` の呼び出し方

Claude Codeのチャットで `/reflect` と入力する。Claudeが `SKILL.md` の手順に従って
memoryの更新（スコア更新・プルーニング・新規追加）を実行する。

### 実行タイミング（「セッション終了」の定義）

以下のタイミングで `/reflect` を実行する：

- タスクが一区切りついたとき（機能追加・バグ修正・調査などが完了した時点）
- Claude Codeを終了する前
- `/clear` でコンテキストをリセットする前
- 長時間のセッションで重要な知見が得られたとき（途中でも可）

**原則**: コンテキストが失われる前に必ず実行する。複数タスクを1セッションで
やる場合でも、区切りごとに実行した方がキーポイントの粒度が揃いやすい。
