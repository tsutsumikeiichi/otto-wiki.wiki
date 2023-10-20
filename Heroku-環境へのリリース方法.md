# 方針
- 週一のリリースで運用を行い、全ての修正は動作確認を行った上でリリースを行う

# スケジュール(目安)
- 火曜日の MTG(11:00~) でリリース内容を共有するため、それまでにはその週のリリース内容を確定させておく
  - 月曜の夜までにレビューを通して PR にマイルストーンをつけておくのがベター
  - MTG の中で上がった軽い修正は、含められそうだったら極力その週のリリースに含める
- 火曜にテストを行う
  - テスト時に見つけた軽いバグですぐに修正できるものはリリースに含める
  - クリティカルなものですぐに直せない場合には、revert するなどしてその PR はリリースに含めずに来週に回す
- 水曜にリリース
    - [[Task Scheduler]]を見つつ、バッチ処理のタイミングでのリリースは避けることが望ましい
    - ユーザーの活動が多い時間帯 (11時~14時/ 17時以降)は避けた方が良いので、10時くらいから準備をして 10:10 くらいにリリースすることが多い
    
# 事前準備
- リリース名(r1234みたいなやつ)を決める
    - 単にインクリメントすれば OK
- https://github.com/MarketingApplications/otonari/milestones からマイルストーンを作成する (作成済であればスキップ)
    - 予定日を入力できるので、一応いれておく
- https://github.com/MarketingApplications/otonari/releases からリリースを作成してDraftとして保存 (作成済であればスキップ)
    - tagは、最初はつけなくていい
    - **ブランチは、developとなっているのをmasterに変更しておく**
- PR にマイルストーンを設定する
    - 基本的にはマージする際に、一番近いマイルストーンをつける
    - ある程度終わる目処が経っている場合や、今週のリリースに含める必要がある場合にはマージ前でもつけておいて良い
    - レビュー済でマイルストーンがついていないものがある場合には、今週のリリースに含めて良いのかを確認した方が良い
- PR の内容を整理するために、ラベルをつける
    - 現状つかっているもの（軽微な順に) internal, admin, migration
      - migration はリリース時に忘れる可能性があるので必須で、残りはパッと見た時にどの程度影響があるのかを把握する程度にしか使用していない
    - 各ラベルの意味は、 https://github.com/MarketingApplications/otonari/labels で見れます

# リリース前日に行うこと
## 1. リリース内容の確定と Release note の記載
- マイルストーンを確認しつつ今週のリリースをまとめておく
  - https://github.com/MarketingApplications/otonari/releases
- MTG のアジェンダの更新
  - リンクがあるので、今週のリリースのリンクと担当者に変更
  - リリース担当者が MTG で内容を共有するので、必要に応じてサマリーを記載
  - https://docs.google.com/document/d/1PbPLjzkYngFzxsDyehWJsRMPqrX46rni9O6-bJGN7oU/edit#
- リリース項目一覧を自動生成する bookmarklet　（ github の PR 一覧画面で milestone で filter した後実行する）
```
javascript:(function(){
var tabletext = "";
tabletext += "Ticket # | PR # | Author | Target | Memo\n";
tabletext += "---------|---------|---------|---------|---------\n";
var rows = document.querySelectorAll('.js-issue-row');
for(i=0; i<rows.length; i++)
{
var row = rows[i];
var title = row.querySelector('.markdown-title').text;
var openedby = row.querySelector('.opened-by');
var pr = openedby.textContent.split("\n")[1].trim();
var author = openedby.textContent.split("\n")[2].replace('by ', '').trim();
tabletext += '---|' + pr + '|@' + author + '|' + title + "|---|\n";
}
prompt('コピーして使ってください',tabletext);
})();
```

## 2. slack にリリース用のスレッドを作成
- `r114リリーススレッド` のようにして、作業の進捗や実行したコマンドなどのログは全てこのスレッドに記載する

## 3. develop to master の PR を作成する
- 先に PR を作成しておけば他のメンバーもわかりやすいのと、実際にリリースする差分を確認できるため先に作成しておく
  - releases に記載した内容と一致するかを確認
- https://github.com/MarketingApplications/otonari/compare/master...develop から `Create pull request` ボタンを押すと楽
- タイトルは `Release 20190529 r4` みたいな感じで

## 4. ~~otonari-api の auto deploy を disabled に変更する~~
**※ リリース対象が確定したあとは auto deploy される develop へのマージはされない（ような運用とする）ので、この手順は不要**
- テスト時にリリース対象外のものがマージされても影響が出ないようにしておく
- otonari-api → Deploy タブ → Automatic deploys の Disable Automatic Deploys をクリック

## 5. テストケースの作成 & テストの実施
- テストケースの作成と実施はリリース担当者が行う
  - 必要に応じて管理画面は運用のメンバーにテストを行ってもらうなどする
- テストの計画等は、GitHub のリリースページに MD（あるいは、別途Google Spreadsheetに記載してリンクを貼る)で適当に記載し、進捗に応じて更新する
  - [otonari リリーステスト](https://docs.google.com/spreadsheets/d/1NjqTxAP2yNJGyTggs6f2I7kIRyT7vO90swV2fVkxQLA/edit#gid=1007465297)
- テスト方法については [テスト方法](https://github.com/MarketingApplications/otonari/wiki/%E3%83%86%E3%82%B9%E3%83%88%E6%96%B9%E6%B3%95) を参照
- テストで問題があった場合は、develop からブランチングして、PR を作って、修正（Revertする場合も同様)   

※ 水曜日にリリースしないといけない理由はないので、テストまですぐに対応が完了した場合には状況に応じて火曜日にリリースしても可

# リリース当日に行うこと
## 1. develop を master にマージする
- 念のためテスト中にリリース対象ではないブランチが マージされていないか確認

## 2. otonari-api 環境に master ブランチを manual deploy
- otonari-api → Deploy タブ から master を指定してデプロイ
<img src="https://user-images.githubusercontent.com/11749585/127264422-55839fb6-7b3f-4d88-bcdc-c016762b5f26.png" width="640">

- ちょっと時間がかかるので並行して3を行う


## 3. DBのスナップショットを取る
  - 事前に `~/.aws/credentials` に `aws_secret_access_key` などを設定する必要あり
    - secret がない場合には DM で共有をします
    ```
    $ AWS_PROFILE=otonari etc/scripts/create-db-snapshot.sh
    ```

## 4. (2の完了後) otonari-api-master を更新
- `Promote to staging` を押して、otonari-api-master を更新
<img src="https://user-images.githubusercontent.com/11749585/127264407-932a735e-02bc-4da5-a08f-1a7e005d6db3.png" width="640">

## 5. 事前に migration を行う場合は実施 (なければスキップ)
- こちらのコマンドで先に migration を実施する `heroku run -a otonari-api-master php src/api/artisan migrate`
  - otonari-api-master の環境変数に本番と同じ DB の環境変数を設定しているため、otonari-api-master 向けに migration を実行すれば可能
- otonari-api-master(staging環境) には NewRelic を導入していないため migrate 実行時に以下のようなメッセージが出るが気にしなくてOK
```
$ heroku run -a otonari-api-master php src/api/artisan migrate
Running php src/api/artisan migrate on ⬢ otonari-api-master... up, run.5026 (Free)
2021-08-25 01:04:24.007 +0000 (4 4) warning: A global default license has not been set or has invalid format. Please add a 'newrelic.license' key in the global php.ini or in the newrelic.ini file, or ensure that a valid license is provided on a per-virtual host or per-directory basis.
2021-08-25 01:04:24.007 +0000 (4 4) warning: couldn't find daemon='/usr/bin/newrelic-daemon' (ENOENT)
...
```

## 6. リリース 
- heroku dashboard で、otonari-api-master 環境の `Promote to production` をクリック
  - commit hash とか差分を確認して、実行
- 万一、直接 otonari-api-production でビルドしてしまった場合は、コマンドラインで `heroku pipelines:promote -a otonari-api-master`
  - コミットが同じ場合には Promote ボタンが押せなくなるので、otonari-api-master を再度ビルドしてもコマンドラインじゃないとリリースができない
- migration がある場合は、コマンドラインで `heroku run -a otonari-api-production php src/api/artisan migrate`
- herokuのconfigを追加・変更する必要があれば、設定する

## 後処理
- 動作テスト
  - 全てをテストする必要はないが、アプリや管理画面が一通り動いていることは確認必須
  - 環境変数の使用など、環境ごとに処理が変わるところはやっておくとベター
- GitHub のリリースページから `yyyymmdd` 形式でタグ名を設定して、Publish ボタンを押す
  - https://github.com/MarketingApplications/otonari/releases
- リリースに使用したマイルストーンはクローズにする
  - その際に次のマイルストーンがなければいくつか作成をしておく
  - https://github.com/MarketingApplications/otonari/milestones
- ~~heroku の otonari-api 環境を develop ブランチのオートデプロイに戻す~~　<- 事前準備で auto deploy を disable にする手順を無くしたので不要
- 必要に応じて stg 環境に develop ブランチをデプロイし直す
  - stg 環境のコードは master になっているため、master と develop に差分がある場合にはやっておくと良い

# ロールバック
- 焦らずに slack で状況を共有してから行いましょう
- 必要に応じて migration の rollback をする
  - 幸いにもまだ本番で行ったことはないので、stg で確認をしてから行ってください
  - `php artisan migrate:refresh --step=1`
- デプロイのロールバックは下記から実行可能
  - https://dashboard.heroku.com/apps/otonari-api-production/activity
