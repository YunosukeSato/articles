# articles

ブログ「何を書いてもいい場所」の記事です。`main`に入った記事が、ブログに公開されます。

## 記事の書き方

`articles/記事名/index.md`を作ります。記事名は半角の英小文字、数字、ハイフンだけで、そのままURLの`/articles/記事名`になります。公開したあとに変えると、リンクが切れます。

```md
---
title: 記事の題名
publishedAt: 2026-12-29
draft: true
---

ここから本文。
```

- `draft: true`を消すと公開されます。下書きも、このリポジトリでは誰でも読めます。
- 書き方は[ZennのMarkdown記法](https://zenn.dev/zenn/articles/markdown-guide)と同じです。使える記法は[見本](articles/sample/index.md)で確かめられます。
- 画像は記事と同じフォルダに置き、`![説明](./画像の名前.png)`と書きます。1枚1MBまでで、位置情報の入った写真は置けません。

記事と画像の無断転載は、ご遠慮ください。
