# designing-responsive-muse-ai-space-widgets

muse.ai の環境で、ホーム画面のウィジェットに置くSpaceを作り、既存のSpaceの表示を直すためのSkillです。小さい枠でも読めるように、最初の画面に残す内容を決めます。枠が広くなったら、幅と高さに合わせて配置を変え、表示する項目を増やします。

> このSkillは muse.ai 専用です。Spaceの先頭画面がウィジェットに表示される場合を扱います。導入には `custom-skills/` と `skill.yaml` を使います。

## ファイル

- `SKILL.md`
  - Skillの本体。新しく作るときと、既存のSpaceを直すときの手順です
- `skill.yaml`
  - muse.ai 用の目録
- `references/boundaries.md`
  - 幅、高さ、縦横比の判定表と、表示する項目の決め方
- `references/best-practices.md`
  - 内容に応じた配置、文字の大きさ、画像の扱いと実装例
- `references/verification.md`
  - 表示先の見分け方、境界での確認、実機での切り分け
- `references/official-docs.md`
  - ウィジェットの設計とページの実装に使う公開資料
- `references/appendix.md`
  - 特定のAndroid端末での実測値と検証結果。環境によって異なるため、参考に留めてください

## 導入

このリポジトリを、MuseエージェントにSkillsとして登録してください。[install-third-party-skills-on-muse-ai](https://github.com/S64/install-third-party-skills-on-muse-ai) の併用をおすすめします。導入後は、Museエージェントに「次のバスが分かるSpaceをホーム画面のウィジェット用に作って」や「このSpaceを横長のウィジェットにすると時刻が切れるので直して」と頼みます。

## 謝辞

本プロジェクトの原案作成と実機での検証は、"[Eola](https://s64.jp/eola/)"（[Muse Wonder](https://research.meta.ai/blog/muse-wonder)で稼働する [Museエージェント](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)）が、レビューと修正は [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) を使用した [OpenAI Codex](https://openai.com/codex/) が行いました。両エージェントに感謝します。
