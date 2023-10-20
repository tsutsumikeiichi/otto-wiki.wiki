## 概要
どちらも現時点では似たような作りになっているためまとめて記載しておきます。

## otonari lite
アンバサダー向けの簡易的な web 版です。
作成当初はオフィスグリコのように会社単位で ottonari を導入してもらうという構想があったため、個人の電話番号に紐付かずに運用できるように作成されました。
現在ではオフィス向けは廃止されたため、 飲食店などのお店においてある PC で操作をするようなイメージです。  

### できること
機能としてはリリース当時の必要最低限のものしかなく、その後機能追加は行われていません。 例えば、店舗詳細に関してはアプリで設定する必要があります。
現時点でできることは下記の4つのみです。

1. 募集中のプロジェクトへ申し込み
2. 応募したプロジェクトの確認
3. 出品したサンプルの確認
4. 報酬の確認

### 流入元
- アンバサダー作成時にメールアドレス登録をして承認されると、URL が記載されたメールが届く
- アンバサダー向け LP のヘッダーにあるログインボタン

### ログイン方法
メールアドレスで認証済のアンバサダーアカウントでログインが可能です。
本番環境以外では、認証コードは `999999` でログイン可能です。

### 構成
src/user 以下にコードがあります。  
サービス名称は otonari lite なのですが、ファイルは ambassador app となっていたり、web app となっていたりします。。  
https://github.com/MarketingApplications/otonari/blob/develop/src/user/public/ambassador-app/index.php  
https://github.com/MarketingApplications/otonari/blob/develop/src/user/resources/assets/js/webApp.js

Vue.js のコンポーネントは components 以下にあります。どのコンポーネントが使用されているかは、ルーティングのファイルを確認してください。  
https://github.com/MarketingApplications/otonari/blob/develop/src/user/resources/assets/js/routes.js

デザインは後述する manager と同じように作成しているため、認証まわりの使いまわせるコンポーネントは使いまわしています。

## otonari manager
アンバサダーマネージャーは、アンバサダーを管理する特別な権限を持った人のことです。 
主に複数店舗を運営しているオーナーやチェーン店のエリアマネージャーのような人を想定しています。  
そのため、マネージャー自体がサンプルを配るということはないのと、アンバサダーと兼任するということもありません。  
通常のユーザーとして使用するということも可能だとは思いますが、あまり想定されていないです。

元々は数 100 件を扱う想定はなかったのですが、タクシーへの導入などにより、1 マネージャーに対して 300 近いアンバサダーが紐づいているアカウントもあります。  
運用をしてもらうには辛い仕様になっていて、実質ほとんど萩野さんが運用している状況です。

### できること
1. アンバサダー追加(審査なし)
2. CSV でまとめてアンバサダー登録(審査なし)
3. 自分が追加したアンバサダーの確認
4. 代理ログイン
5. 口座設定
6. 報酬確認

### 知っておいたほうが良い仕様
変わるかもしれないので参考程度に

1. 代理ログインについて    
マネージャー権限を持ったアカウントからサンプルの発注や出品などはできません。  
マネージャー画面から、紐づいているアンバサダーとして代理ログイン(クリックするだけ)をすることで、そのアンバサダーとして otonari lite にログインをして発注することができます。

2. 振り込みについて
アンバサダー毎に口座の登録はできないです。マネージャーが 1 つ口座を登録して、その口座に対して紐づいているアンバサダーの活動分を全てまとめて振り込みます。  
DB の構造としては、アンバサダー毎に口座情報を持っていて、画面上から口座を登録したらまとめて insert or update をするようになっています。  
全て同じ口座情報が登録されている前提なので、オペレーションでもし変更する場合には、マネージャーに紐づいているアンバサダーの口座情報は全て同じになるようにしてください。

### 流入元
- URLは公開されておらず、必要なユーザーと萩野さんが直接やりとりを行う

### ログイン方法
Admin のアンバサダーマネージャーの項目からアカウントの追加が可能です。
追加したメールアドレスでログインできます。認証コードは otonari lite と同様に `999999` でログイン可能です。

### 構成
src/user 以下にコードがあります。あとは lite と同じため、説明は省略します。  

https://github.com/MarketingApplications/otonari/blob/develop/src/user/public/manager-app/index.php  
https://github.com/MarketingApplications/otonari/blob/develop/src/user/resources/assets/js/webAmbassadorManager.js  
https://github.com/MarketingApplications/otonari/blob/develop/src/user/resources/assets/js/ambassadorManagerRoutes.js  

## 開発方法
基本的には Admin と同じですが、ディレクトリが src/user 以下となるので、そこだけ読み替えて下記の wiki を参考にしてください。

[VueJSでのadmin画面の開発](https://github.com/MarketingApplications/otonari/wiki/VueJS%E3%81%A7%E3%81%AEadmin%E7%94%BB%E9%9D%A2%E3%81%AE%E9%96%8B%E7%99%BA)

それぞれ機能がかなり少ないので、現時点では 10 分もかからずに全て触ることができます。
ルーティングからどのページでどのコンポーネントが使われているか確認するか、[Vue.js devtools](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en) をインストールしておけば、ブラウザからコンポーネントの構成の確認ができます。

<img width="960" alt="Screen Shot 2021-08-17 at 17 50 27" src="https://user-images.githubusercontent.com/11749585/129823997-4f483759-46a1-42ea-ac15-971144957c36.png">

## 動作確認について
動作確認は Mac の chrome, safari と Windows のエッジは最低限行ってください。 明記はしてないですが、IE は対象外です。

## 補足
Adminを参考に作成されていてるため、token を session storage に保存しています。    
そのため毎回ログインをしないといけなくなっていて、今後使用するユーザーが増えるのであればここら辺の作りも見直す必要があるかもしれません。
