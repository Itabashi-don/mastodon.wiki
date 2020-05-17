## 概要
Mastodonに引用ブースト機能を実装します。


## 仕様

<details Open>
  <summary>全バージョン共通</summary>

  * 引用元の公開範囲が`private`以上の場合は引用不可
</details>

<details>
  <summary>v3.1.4 から</summary>

  * `statuses`テーブルに`quote_id`インデックスを追加
  * 外部には特定の書式にフォーマットされ、投稿される
    ```
    引用時のトゥート内容
    ~~~~~~~~~~
    [トゥートのURL]
    ```

  * [引用元にメンションする]をOnにしたとき、投稿にメンションが自動付与される
</details>

<details>
  <summary>v2.5.0 から</summary>

  * [引用元に通知する]をOnにしたとき、投稿にメンションが自動付与される (`v2.9.2` まで)
</details>

<details>
  <summary>v2.4.4 から</summary>

  * 特定の書式にフォーマットされ投稿される
    ```
    引用時のトゥート内容
    ~~~~~~~~~~
    [トゥートのURL]
    ```

  * 引用ブースト投稿に添付されたURLのクリック時、インスタンス内でページ遷移が発生する (`v2.9.2` まで)
</details>


## モジュールのブランチ
* [v3.1.4](./../tree/feature/quote@3.1.4)
* [v2.9.2](./../tree/feature/quote@2.9.2)
* [v2.9.2](./../tree/feature/quote@2.9.2)
* [v2.8.1](./../tree/feature/quote@2.8.1)
* [v2.7.1](./../tree/feature/quote@2.7.1)
* [v2.6.4](./../tree/feature/quote@2.6.4)
* [v2.6.1](./../tree/feature/quote@2.6.1)
* [v2.5.2](./../tree/feature/quote@2.5.2)
* [v2.5.1](./../tree/feature/quote@2.5.1)
* [v2.5.0](./../tree/feature/quote@2.5.0)
* [v2.4.4](./../tree/feature/quote@2.4.4)