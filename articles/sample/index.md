---
title: 記法の見本
publishedAt: 2026-12-28
draft: true
---

ページの先頭で大きなクエリを書き、結果を props で配る。その形をやめて、必要なフィールドをコンポーネント自身に宣言させる方法を整理します。

## クエリがページに集まると起きること

一覧画面のクエリを 1 本にまとめると、最初は見通しがいい。困るのは、カードの表示を **1 行減らしたとき**に、対応するフィールドも消してよいか判断できないこと[^1]。

[^1]: 使わないフィールドまで取得してしまうことを、オーバーフェッチと呼ぶ。

- 消し忘れても動作は変わらない
- レビューでも見つかりにくい
  - 型チェックも通ってしまう

## 使う側で宣言する

カードは自分の fragment を持ち、`props` ではその参照だけを受け取る。

```tsx:PostCard.tsx
const PostCardFragment = graphql(`
  fragment PostCard on Post {
    title
    publishedAt
  }
`);

export function PostCard(props: Props) {
  const post = useFragment(PostCardFragment, props.post);
  return <h2>{post.title}</h2>;
}
```

差分も Zenn と同じ書き方で出せる。

```diff tsx:PostList.tsx
-  const title = props.post.title;
+  const post = useFragment(PostCardFragment, props.post);
```

:::message
fragment を分けても、リクエストの数は増えない。
:::

:::message alert
古いキャッシュが残っていると、型の生成に失敗することがある。
:::

:::details 親の側で title も使いたいとき
親のクエリにも `title` を書く。同じフィールドを二度書いても、結果は 1 つにまとめられる。
:::

### 分ける目安

| 部品 | fragment | 理由 |
| --- | --- | --- |
| 記事のカード | 持つ | 表示とクエリを同時に直せる |
| ボタン | 持たない | 文字列を受け取れば足りる |

1. まず一番よく使うカードから分ける
2. 親のクエリから、不要になった項目を消す

> 引用した文章は、このように表示される。

- [x] カードを分ける
- [ ] 一覧を分ける

くわしくは [GraphQL Code Generator の公式サイト](https://the-guild.dev/graphql/codegen) にある。

![四角い見本の画像](./cover.png)
*画像の説明*
