# エモカメ / EmoCame — legal documents

iPhoneアプリ「エモカメ（EmoCame）」のプライバシーポリシーと利用規約を公開するためのリポジトリです。

- プライバシーポリシー: [日本語](https://gatorpanicfactory.github.io/emocame-legal/privacy-ja.html) / [English](https://gatorpanicfactory.github.io/emocame-legal/privacy-en.html)
- 利用規約: [日本語](https://gatorpanicfactory.github.io/emocame-legal/terms-ja.html) / [English](https://gatorpanicfactory.github.io/emocame-legal/terms-en.html)

## 更新方法

各HTMLは手書きせず、原本のMarkdownから生成しています。

- 原本: `ProductWork/docs/emo_kame/` 内の `privacy_policy_{ja,en}.md`、`terms_of_use_{ja,en}.md`
- 生成: `ProductWork/tools/build_emocame_pages.py` を実行すると、このディレクトリのHTMLが上書きされる

原本を編集 → スクリプト実行 → ここでコミットしてpush、の順で更新してください。
`.nojekyll` は Jekyll のビルドを介さず、置いたHTMLをそのまま配信させるために必要です。
