# 横尾 健人 個人ホームページ（GitHub Pages + Jekyll + Blog）

GitHub が自動でビルドするので、Markdown / YAML を書いて push するだけで更新されます。
（GitHub のWeb画面から直接ファイルを編集しても反映されます）

## 公開手順

1. GitHub で **`USERNAME.github.io`** という名前の public リポジトリを作成（USERNAME は自分のユーザー名）
2. このフォルダの中身を push
3. リポジトリの Settings → Pages → Source を「Deploy from a branch」、Branch を `main` / `(root)` に
4. 数分後に `https://USERNAME.github.io/` で公開
5. `_config.yml` の `url` と、`_data/profile.yml` の GitHub リンクの `USERNAME` を書き換え

> リポジトリ名を `homepage` などにした場合は `https://USERNAME.github.io/homepage/` になります。
> そのときは `_config.yml` の `baseurl: "/homepage"` を設定してください
> （ブログ本文や `_data/*.yml` で `/assets/...` と書いたリンクは `/homepage/assets/...` に直す必要があります）。

## ページ構成

| URL | 内容 | ファイル |
| --- | --- | --- |
| `/` | トップ（プロフィール・研究・ニュース・ブログ最新・経歴・業績・教育・連絡先・リンク集） | `index.md` + `_layouts/home.html` |
| `/en/` | 英語版トップ（同じデータの英語欄を表示） | `en/index.md` |
| `/blog/` | ブログ一覧（年別・タグ別） | `blog/index.html` |
| `/blog/YYYY/MM/DD/タイトル/` | 各記事 | `_posts/*.md` |
| `/feed.xml` | ブログのRSS（自動生成） | — |

## どこを書き換えるか

| やりたいこと | 編集するファイル |
| --- | --- |
| 名前・所属・写真・リンク・経歴・教育・学会・受賞・研究費 | `_data/profile.yml` |
| 研究テーマ（3本） | `_data/research.yml` |
| ニュース | `_data/news.yml`（上に足す） |
| 業績（原著・国際会議・国内学会・その他） | `_data/publications.yml` |
| トップの自己紹介文（任意） | `index.md` の本文 |
| 履歴書（PDF）のダウンロードボタン | `assets/files/CV_yokoo.pdf` を置く（パスは `_data/profile.yml` の `cv`。ファイルが無い間は非表示） |
| 講義資料・シラバス | `_data/profile.yml` の `teaching` の各行に `links` を足す |
| 発表スライド | `_data/publications.yml` の該当する発表に `links`（label: Slides）を足す |
| リンク集（Contact の下） | `_data/links.yml` |
| 色・フォント | `assets/css/main.css` の先頭 `:root` |

業績の著者名のうち `K. Yokoo` / `横尾健人` / `横尾 健人` は自動で太字・下線になります
（表記を変えたら `_layouts/home.html` の `replace` を合わせて修正）。

## ブログ記事の書き方

`_posts/2026-12-01-my-first-note.md` のように **日付-英数字.md** でファイルを作ります。

```markdown
---
title: "記事タイトル"
summary: "一覧に出る一行説明"
tags: [研究メモ, CFD-DEM]
image: /assets/img/blog/cover.jpg   # 任意：記事上部の画像
math: true                          # 数式を使うときだけ
---

本文（Markdown）。画像は assets/img/blog/ に置いて
![説明](/assets/img/blog/photo.jpg)

別行立ての数式は前後を空行にして

$$
Ma = -\frac{\partial \sigma}{\partial T}\frac{\Delta T L}{\mu \alpha}
$$

文中の数式も $$\sigma$$ のように $$ で囲みます（kramdown の仕様）。
```

- 未来の日付の記事は、その日になるまで公開されません
- 下書きは `_drafts/` フォルダに置けば公開されません

## ローカルでプレビュー（任意）

Ruby が入っていれば：

```bash
bundle install
bundle exec jekyll serve
# → http://localhost:4000
```
