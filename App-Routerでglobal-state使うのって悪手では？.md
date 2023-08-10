topに`’use client’`宣言したら、それ以下のコンポーネントなどもクライアントサイドレンダリングになるはず。app router使う意味がなくね？

https://nextjs.org/docs/getting-started/react-essentials#the-use-client-directive

> `"use client"` *sits* between server-only and client code. It's placed at the top of a file, above imports, to define the *cut-off* point where it crosses the boundary from the server-only to the client part. Once `"use client"` is defined in a file, all other modules imported into it, including child components, are considered part of the client bundle.
> 

ファイルにインポートされた子コンポーネントを含め、全てのモジュールがクライアントバンドルとなる

https://nextjs.org/docs/getting-started/react-essentials#context

> With the provider rendered at the root, all other Client Components throughout your app will be able to consume this context.
> 

> **Good to know**: You should render providers as deep as possible in the tree – notice how `ThemeProvider` only wraps `{children}` instead of the entire `<html>` document. This makes it easier for Next.js to optimize the static parts of your Server Components.
> 

childrenをラップすることでサーバーコンポーネントの最適化が行われる？

useContextではchildrenをラップしている

→ インポートしたモジュールがクライアントサイドレンダリングになるため、サーバーサイドコンポーネントもクライアントとして読み込まれるわけではないということか？

childrenならokというのが分からんが、内部動作的な話になってきそう…

まーなんか最適化されると書いてあるし使って良いのかな。サーバーコンポーネントがクライアントコンポーネントとして扱われてしまうと言う懸念はなさそう。

useContextとuseReducerの実装は以下を参考に行なった。
https://react.dev/learn/scaling-up-with-reducer-and-context