[[한국어](README.md)] [日本語]

# DokBak.github.io

DokBak の開発記録ブログです。開発環境の設定（Homebrew、Java、Git など）と作業記録を韓国語・日本語でまとめています。

- サイト: https://dokbak.github.io
- 構成: Jekyll + GitHub Pages
- テーマ: [Mr. Green Jekyll Theme](https://github.com/MrGreensWorkshop/MrGreen-JekyllTheme)（MIT、`LICENSE.txt`）

## ローカル実行

```sh
bundle install
bundle exec jekyll serve
```

http://localhost:4000 で確認します。

## フォルダ

| パス | 内容 |
| --- | --- |
| `_posts/` | 韓国語の投稿 |
| `ja/_posts/` | 日本語の投稿 |
| `_data/owner/` | サイト所有者情報（言語別） |
| `_data/conf/main.yml` | サイト設定 |
| `assets/img/posts/` | 投稿画像 |
