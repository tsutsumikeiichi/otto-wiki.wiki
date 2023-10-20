## 概要
問い合わせやクーポンの設定など、アプリの中から webview として開かれることが前提となっているコードがいくつかある。  
これらのコードはアプリと連携して動くようになっている箇所もある。  

### コードの置き場所
#### otonari-web リポジトリ
- 規約や FAQ などの静的サイト(API リクエストなし)

#### otonari リポジトリ
- API リクエスト有りの場合は otonari リポジトリの [user ディレクトリ](https://github.com/MarketingApplications/otonari/tree/develop/src/user) に追加
- 退会処理に関しては otonari-web から otonari に移行完了したが、 現状では問い合わせや通報は otonari-web に残ったままになっている


## アプリとの連携
- リクエストヘッダーの生成  
API を使用する場合には、auth_token や client_token などが必要になります  
JS からアプリのコードを呼び出し、アプリ側で生成されたリクエストヘッダーを使用して axios でリクエストを送ります  
JS でもできますが、webview の問い合わせなどはそれ単体ではユーザーの情報は持っていません。  
ユーザーがの情報を渡してもらえば JS でも生成はできますが、それならそのままアプリの関数を使用してしまった方が楽だと判断しました。
https://github.com/MarketingApplications/otonari/blob/develop/src/user/resources/assets/js/_api.js
  
アプリの関数を実行する用のファイルにまとまってないです  
下記のようなコードは全てアプリ側で定義されている処理を実行しています

```js
window.androidApp
window.webkit.messageHandlers
```

アプリ側には成功した時に実行してもらう関数名とエラーの時に実行してらもう関数名を渡しています    
もし連携周りで怪しい箇所があれば、まずは `JS → アプリ` の処理が正常に行われているか、`アプリ → JS` の処理が実行されているかを切り分けると良いです  

```js
generateRequestHeaders(JSON.stringify({
  "queryString": query,
  "body": data,
  "onSuccess": onSuccess,
  "onError": onError
}))
```

そのほかは、退会が完了したタイミングで、アプリ側のログアウト機能を実行しています

- アプリから使用されているかの判定方法  
_api.js で export している available を使用すれば判定可能
  
## 補足
- API.js と /utils/_api.js の 2 つがある
  - API.js は JS でリクエストヘッダーを生成してリクエストを送る処理
    - Admin や otonari lite などはユーザーがログインをして使用するので、JS でリクエストヘッダーの生成が可能
  - _api.js を捨てたいと思った場合、アプリから auth_token を受け取り、それも元に API.js を使用するという手もあります
    - 以前は get パラメータに `?auth_token=***` としていたのですが、ログに残ってしまうため廃止しました(ちょっとまだ残ってるかも)
- ネイティブアプリのコードを実行する際に、特定のドメインや URL からでないと実行できないという制約は入ってないです
- 今まで webview で実行してない処理を行う場合には、要テストです
  - 例えばファイルアップロードをする時に、Android 側のみアプリにコードを追記しないと動かなかったなど多々有ります
