# Muse Skills Collection ― 実際に使っているスキル集

Muse（MetaのパーソナルAIエージェント）で実際に運用しているスキルを、用途別に整理したコレクションです。

## このリポジトリの方針

- **索引が中心**：他者のスキルは本文を転載せず、配布元へのリンクと「実際にどう使っているか」のメモだけを載せます。ライセンスとクレジットは各配布元に従って下さい
- **オリジナルは本文を収録**：`skills/` フォルダには、このリポジトリ独自のスキルを SKILL.md 形式で収録します（MITライセンス）
- **実運用ベース**：机上の選定ではなく、日々の運用で使っているものだけを載せます

## 収録オリジナルスキル

| スキル | 内容 |
|--------|------|
| [multi-ai-handoff](skills/multi-ai-handoff/SKILL.md) | 複数のAIサービス間で、構造化された要約を使って文脈を引き継ぐためのスキル |

## おすすめコレクション（配布元リンク）

| コレクション | 内容 | 使い方メモ |
|-------------|------|-----------|
| [muse-skills-collection](https://github.com/muse-skill-collection/muse-skills-collection) | 大規模なスキルパック | 土台として一括導入し、必要なものから使う |
| [awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) | Museスキルの精選リスト | 新しいスキル探しの起点にする |
| [claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) | コンテンツ制作系 | 記事・投稿まわりの作業に使う |
| [social-media-skills](https://github.com/social-media-skills/skills) | SNS運用系 | 投稿・分析まわりに使う |
| [universal-video-skills](https://github.com/svenkatreddy/universal-video-skills) | 動画制作系 | 動画の企画・編集補助に使う |
| [social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) | SNSリサーチ系 | 競合・話題の調査に使う |

## 個別スキル（配布元リンク）

| スキル | 配布元 | 使い方メモ |
|--------|--------|-----------|
| find-skills | [vercel-labs/skills](https://github.com/vercel-labs/skills) | 「必要なスキルを探して」と頼む時の入口 |
| ui-ux-pro-max | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | UI/UX設計の補助 |
| last30days | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 直近の話題・動向のリサーチ |
| supermemory | [supermemoryai/muse-supermemory](https://github.com/supermemoryai/muse-supermemory) | 会話メモリの保存・想起 |
| finance-manager | [ailabs-393/ai-labs-claude-skills](https://github.com/ailabs-393/ai-labs-claude-skills) | お金の管理まわり |
| humanizer | [blader/humanizer](https://github.com/blader/humanizer) | 文章を自然な人の文体に整える |
| muse-agent-operations-kit | [Chisiki1/muse-agent-operations-kit](https://github.com/Chisiki1/muse-agent-operations-kit) | エージェント運用の設計キット。段階的に導入して運用中（派生・関連資料は multi-ai-operations 側に収録） |

## 使い方

オリジナルスキルは、Muse のカスタムスキル置き場にフォルダごと配置すると使えます。

```
~/workspace/custom-skills/<スキル名>/SKILL.md
```

索引のスキルは、各配布元の手順に従って導入して下さい。

## 関連リポジトリ

- [multi-ai-operations](https://github.com/techvogue-ai/multi-ai-operations) ― 複数AIの運用設計（共通プロンプト、デバイス横断、制約環境の設計）

## ライセンス

`skills/` フォルダのオリジナルスキルは MITライセンスです。索引で紹介している各スキル・コレクションのライセンスは、それぞれの配布元に従います。
