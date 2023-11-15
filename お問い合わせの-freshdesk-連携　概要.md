2022/9/15 以降、お問い合わせ（inquiry)は freshdesk という SaaS サービスを使って管理する仕様となった。
以下に、freshdesk との連携についての概要や注意点をまとめる。

# 導入経緯

otonari サービス開始当初より、お問い合わせは otonari 内の機能を使って管理してきた。
サービスの成長に伴いお問い合わせの数も増加していき求められる管理機能も増えていったが、自前で機能開発を続けるより外部サービスを利用するほうがメリットが大きいと判断し、いくつかの SaaS を比較検討した結果 freshdesk を導入することとなった。

# 連携概要

## データの対応表

| otonari | freshdesk |
| ------- | --------- |
| inquiry | チケット     |
| message | 公開メモ    |
| user    | 連絡先     |

## 連携方法

`otonari -> freshdesk` は freshdesk API を利用する。

https://developers.freshdesk.com/api/

`freshdesk -> otonari` は freshdesk の自動化機能の Webhook を利用する。

https://support.freshdesk.com/en/support/solutions/articles/132589-using-webhooks-in-automation-rules-that-run-on-ticket-updates

## 連携の流れ

### otonari:新規お問い合わせ(inquiry) -> freshdesk:チケット

新規に inquiry が生成されるタイミングで freshdesk にチケットを作成する。
inquiry が生成されるタイミングは以下のとおり。

* ユーザー / アンバサダーが otonari アプリ / otonari Web の問い合わせフォームに投稿
* admin メッセージに対してユーザーが返信（freshdesk 連携実装時からの新規仕様）
* close になった inquiry のチャンネルにユーザーがメッセージを投稿

### freshdesk:公開メモ -> otonari:メッセージ

freshdesk でチケットに公開メモを追加すると、otonari にメッセージとして連携される。
非公開メモは連携されない。

### otonari:inquiry へのメッセージ -> freshdesk:公開メモ

otonari で inquiry チャンネルにメッセージが投稿されると、freshdesk のチケットに公開メモが追加される。
freshdesk 連携のリリース前の inquiry に対してメッセージが投稿された場合は、チケットとそれに紐づくメッセージがすべて連携される。

### otonari:ユーザー　-> freshdesk:連絡先

otonari のユーザーは freshdesk の連絡先として連携される。

チケット作成時にユーザーに対応する連絡先が存在しなければ追加され、存在する場合は名前の更新を行う（名前は随時変更されうるため）。メッセージの連携時にも名前の更新を行う。

freshdesk の連絡先には **unique_external_id** というフィールドがあり、ここに open_id をセットすることでユーザーの紐付けを行っている。

## 連携時のデータ形式

### チケットタイトル

`[{inquiry_id}]{inquiry 本文の先頭２４文字}`

本番環境以外では環境名が接頭に付加される。

### チケット本文

```
{問い合わせ本文}
{user-agent}
{(admin メッセージへの問い合わせであれば) admin メッセージの最新3件}
{(プロジェクトへの問い合わせであれば) プロジェクトの情報}
{(ユーザーがアンバサダーであれば) アンバサダー詳細ページの URL}
```

### ユーザーからのメッセージ

```
{メッセージ本文}
{user-agent}
```
画像の投稿であれば HTML タグに変換される。

### freshdesk からのメッセージ
```
{メッセージ本文}
```
メッセージは以下の加工がされる。

* 本文中に <img> タグが含まれる場合は、画像を s3 に保存して本文をその URL だけに書き換える（otonari メッセージで画像を表示する仕様に合わせた）
* 添付ファイルの情報はすべて削除
* HTML タグはすべて削除（装飾不可）
* HTML エンティティは参照先の文字列に変換（アンパサンドや絵文字を正常に表示させるため）

## 連携元環境が混在することへの対応

freshdesk には sandbox の機能があるが、現在利用しているプラン（Pro）では使用できないため、開発環境と本番環境のデータが混在することになる。

オペレータ・システムともに、データの連携元がどの環境かを識別できる必要があるため、以下の仕様でデータを保持することとしている。

* チケットタイトルの接頭に本番環境以外であれば環境名を付加
* チケットのカスタムフィールド `otonari_env` に環境名を保持
* チケットのカスタムフィールド `otonari_is_production` に本番環境であれば 1 を保持 -> otonari からの検索クエリと freshdesk の自動化の条件に利用
* 連絡先の名前の接頭に本番環境以外であれば環境名を付加
* 連絡先の `uniquie_external_id` の接頭に本番環境以外であれば環境名を付加 -> 環境ごとのユニーク性を担保

# 設定

## otonari

_[環境変数]_

| key | value |
| ------- | --------- |
| FRESHDESK_API_ENDPOINT | freshdesk API のベース URL     |
| FRESHDESK_KEY | freshdesk APi 呼び出し時に使う API Key    |
| FRESHDESK_WEBHOOK_KEY    | freshdesk から otonari の WebHook を呼び出すときに使う Key <br>(freshdesk の Webhook 設定にはこの値を base64 エンコードしたものを指定する)     |

## freshdesk

_[ソース]_

freshdesk のチケットには、チケットの生成元を示すソースというフィールドが標準で存在している。（メールやポータルなど）

ソースの項目は任意で追加可能であり、今回の freshdesk 連携で作成されるチケットについては otonari から連携されたものとわかるように *otonari App* というソースを追加して利用している。

_[カスタムフィールド]_

チケットには、カスタムフィールドと呼ばれる任意の属性を追加することができる。

otonari 側のデータとの紐付けやデータ連携元の識別を可能にするため、いくつかのカスタムフィールドを追加している。

| name | value |
| ------- | --------- |
| otonari_inquiry_id | inquiry の ID     |
| otonari_channel_id | inquiry channel の ID    |
| otonari_ambassador_id    | ambassador の ID |
| otonari_env | otonari の環境名<br>本番環境:production<br>heroku環境:heroku アプリ名<br>個人環境:local |
| otonari_is_production | 本番環境であれば 1 <br>Webhook の条件に otonari_env が使えなかった（おそらく文字列型のカスタムフィールドは条件に使えない）ため追加した |

_[自動化ルール]_

チケットに公開メモが追加されたときに otonari にメッセージを連携させるために自動化ルールを追加している。

本番環境用：
<img width="920" alt="スクリーンショット 2022-09-21 17 19 09" src="https://user-images.githubusercontent.com/11945759/191453249-17972055-1d23-4cf7-9d4b-b9fe6e52cef6.png">

開発環境用：
<img width="919" alt="スクリーンショット 2022-09-21 17 19 32" src="https://user-images.githubusercontent.com/11945759/191453320-817f0555-0d0e-4ee3-827f-e3af965b05c6.png">

Webhook へのリクエストボディーは以下の形式。

```
{
	"otonari_inquiry_id": "{{ticket.cf_otonari_inquiry_id}}",
	"otonari_channel_id": "{{ticket.cf_otonari_channel_id}}",
	"reply_message": "{{ticket.latest_public_comment}}"
}
```

# 諸注意事項

## チケット/連絡先 登録後に検索対象に反映されるまでのタイムラグ

freshdesk にチケットや連絡先を登録した直後に登録したデータを API で検索すると、存在するはずなのに検索結果が 0件となる場合がある。ある程度時間をおくと、同じ条件で検索して見つかるようになる。検証したところ、30秒程度のタイムラグは頻繁に発生するようであった。

登録直後に検索するロジックがあるため、検索のリクエストはタイムラグを考慮して 4秒 おきに 10回までリトライする仕様とした。また、本仕様によりジョブのプロセスの起動時間が長くなることがありうるため、ジョブのタイムアウト時間を 30秒 -> 180秒に増加させた。

## 文字列型カスタムフィールドを使った検索クエリ

チケット検索時にクエリにはカスタムフィールドを指定することができるが、文字列型のカスタムフィールドはフィールド名指定の検索ができず、すべて `custom_string` というフィールドを検索対象にする必要がある。

https://developers.freshdesk.com/api/#filter_tickets

リファレンスには仕様の明確な記述はないが、custom_string を使えという記述はある。
