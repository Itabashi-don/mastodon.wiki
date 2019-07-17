## 概要
Mastodonに引用ブースト機能を実装します。


## 仕様
* 特定の書式にフォーマットされた後、投稿される
  ```
  引用時のトゥート内容
  ~~~~~~~~~~
  [トゥートのURL]
  ```

* 引用ブースト投稿に添付されたURLのクリック時、インスタンス内でページ遷移が発生する
* 公開範囲が`private`以上の時、無効化される
* [引用元に通知する]をOnにしたとき、投稿にメンションが自動付与される (`v2.5.0`～)


## モジュールのブランチ
* [v2.9.2](./../tree/feature/quote@2.9.2)
* [v2.8.1](./../tree/feature/quote@2.8.1)
* [v2.7.1](./../tree/feature/quote@2.7.1)
* [v2.6.4](./../tree/feature/quote@2.6.4)
* [v2.6.1](./../tree/feature/quote@2.6.1)
* [v2.5.2](./../tree/feature/quote@2.5.2)
* [v2.5.1](./../tree/feature/quote@2.5.1)
* [v2.5.0](./../tree/feature/quote@2.5.0)
* [v2.4.4](./../tree/feature/quote@2.4.4)