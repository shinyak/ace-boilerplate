# ACE Boilerplate

Claude Code で **Agentic Context Engineering（ACE）** を運用するための雛形リポジトリ。

セッションを重ねるごとに知見を蓄積し、AIの判断精度を継続的に高めるための
コンテキスト管理の仕組みをすぐに使い始められる。

## 使い方

```bash
# 1. このリポジトリの .claude/ ディレクトリをプロジェクトにコピー
cp -r /path/to/ace-boilerplate/.claude /path/to/your-project/

# 2. CLAUDE.md の 【】 箇所をプロジェクトに合わせて書き換える
#    → .claude/CLAUDE.md を編集

# 3. Claude Code でプロジェクトを開き、セッションを始める

# 4. 作業後に /reflect と入力して知見を蓄積する
```

## 構成

```
.claude/
├── CLAUDE.md                  # プロジェクト方針・ACE運用設定（要カスタマイズ）
├── memory/
│   ├── strategies.json        # 実装パターン・設計判断の蓄積
│   ├── domain_knowledge.json  # API仕様・制約・ドメイン知識の蓄積
│   └── failure_modes.json     # 失敗モードと回避策の蓄積
└── skills/reflect/
    ├── SKILL.md               # /reflect スキル本体
    └── docs/
        ├── README.md          # ACE運用ガイド
        ├── setup.md           # 導入手順詳細
        └── scoring_design.md  # スコアリング設計ノート
```

## ドキュメント

詳細は `.claude/skills/reflect/docs/` を参照。

- **ACE概要・運用方法** → `docs/README.md`
- **導入手順・CLAUDE.mdテンプレート** → `docs/setup.md`
- **スコアリング設計・カスタマイズ** → `docs/scoring_design.md`
