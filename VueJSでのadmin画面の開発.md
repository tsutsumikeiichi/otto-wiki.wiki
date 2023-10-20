# 環境の準備

```
cd src/admin
yarn install (if needed)
yarn run watch
```

これで、ソースを更新したら即時ビルドが走ります。docker-compose経由で実行するのは、必要に応じて。
Mac上で実行しても、特に問題は無いと思います。ただし、node_modules/は共用できないので、注意。

http://local-admin.otonari.love/
にアクセスして「login」ボタンが出れば、ひとまずOK。

herokuでは、adminとapiを同じドメインで動かすので /admin/ で動くようにしてあります。
ローカルと本番では、adminとapiは別ドメインです。apiサーバのホスト名は、HTML内の

```
  <meta name="api-endpoint" content="http://local-api.otonari.love/">
```

で指定できます。省略時は同じホストになります。

# 認証

userを作ったあと、user_identitiesテーブルにGoogleアカウントのメールアドレスを登録します。
また、clientとして使うなら、client_usersテーブルにもマッピングを登録します。
あるいは、adminとして使うなら、user_privilegesを設定します。
clientでもadminでも無い場合は、現状では、ログインを拒否します。

## 初期データの追加
PR 環境作成時にこのスクリプトを使用してセットアップしているので、同じことをローカルでもやれば OK (ちょくちょく変更があって make とかでできるようにはなっていない)  
https://github.com/MarketingApplications/otonari/blob/develop/etc/scripts/setup-pr-env.sh#L30

```bash
$ docker-compose exec otonari_workspace bash
$ cd api
$ php artisan migrate --seed
$ php artisan db:seed --class=FakeDataSeeder
# スプレッドシートにユーザー一覧があり、そのデータを読み込ませる
$ curl -sL "https://docs.google.com/spreadsheets/d/e/2PACX-1vTgRNUFU76fn8tL3PpLTR7Dxx7D6KyXMr8_OEoe-PAiqFSJg5bA4vv2_-lH9D-XXEGIMkoVBF0kG4gY/pub?output=tsv" | php artisan otonari:import-admin-users
```

# APIコール

`js/utils/API.js` を使ってください。get(url)のquery stringは、とりあえずは、自前で組み立ててください。
そのうち、optionalな2番目の引数で処理できるようにすると思いますが...

# ルーティング

SPA的なpath毎に何の処理をするか、については、
https://github.com/MarketingApplications/otonari/blob/master/src/admin/resources/assets/js/app.js
の `routes` という変数に書きます。書き方は、
- チュートリアル https://router.vuejs.org/ja/guide/essentials/dynamic-matching.html あたり
- リファレンス https://router.vuejs.org/ja/api/#routes
- サンプル https://github.com/vuejs/vue-router/tree/dev/examples
を見てください。

# コンポーネント

独自に作れる部品です。各pathに対応する画面も、コンポーネントとして作ります。
共通の部品が出てきたら、積極的にコンポーネント化しましょう。ただし、コンポーネント分割をすると、コンポーネント間のデータ連携についても考える必要があるので、状況によっては、割と大変かもしれません。
JS, CSS, テンプレートをまとめて、 `js/components/` 以下に `.vue` という拡張子で保存しておくと便利です。

子コンポーネントを使うには、以下の手順を踏みます。

- JSパートのトップレベルでimportする
- componentsプロパティで、Object(=辞書)として宣言する
- テンプレートパートで、上記で宣言した辞書のkeyを使ってインスタンス化する（必要に応じて、属性設定できる)

# 見慣れない書き方
https://jp.vuejs.org/v2/guide/syntax.html#v-on-%E7%9C%81%E7%95%A5%E8%A8%98%E6%B3%95

```
<Tag :current="current" @onclick="onClicked" />
```

- 属性の先頭に:をつけると、コードとして評価されます ( `v-bind:` と同じ)
- 属性の先頭に@をつけると、イベントハンドラの設定になります ( `v-on:` と同じ)

# Vuex

いまのところVuexは導入していません。

# ライフサイクルイベント

https://jp.vuejs.org/v2/guide/instance.html#%E3%83%A9%E3%82%A4%E3%83%95%E3%82%B5%E3%82%A4%E3%82%AF%E3%83%AB%E3%83%80%E3%82%A4%E3%82%A2%E3%82%B0%E3%83%A9%E3%83%A0

# tool
[Vue.js devtools](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en) をインストールしておけば、ブラウザからコンポーネントの構成の確認ができます。

<img width="960" alt="Screen Shot 2021-08-18 at 10 56 17" src="https://user-images.githubusercontent.com/11749585/129824290-08b9cdac-2bb9-42bb-83a7-fc30bda6ead7.png">

