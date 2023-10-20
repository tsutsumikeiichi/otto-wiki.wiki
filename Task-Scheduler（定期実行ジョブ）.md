heroku schedulerの画面が見づらいので、こっちにも書く

|時間(UTC)|時間(JST)|説明|コマンド|
|--|--|--|--|
|毎時|毎時|Import voided purchase with Google Play API|android:import-voided|
|12:00AM|9:00|応募期日の到来した、shareとprojectをcloseにする|shareAndProject:closeOfDeadline|
| 1:00AM|10:00|出品者にshareの応募期日の通知をする|shareAndProject:notificationOfDeadline|
| 7:00AM|16:00|非配布日数が続いたアンバサダーに警告、再連絡のメッセージを送信または、アカウント停止する|dormancy:ambassadorDormancy|
| 3:00PM| 0:00|アンバサダーへの報酬金額を集計して保存する|reward:save (月初の場合のみ)|
| 10分毎| 10分毎|リクエストの処理時間の統計をとってログに出力|etc/scripts/monitor.php|
|12:30AM|9:30|プロジェクトの期間終了に配布数を達成していないアカウントを救済する。停止回数に達したアカウントは停止する|ambassador:relaxLimit|
| 4:00PM| 1:00|使用期限の到来した、otto資産を記帳する|assets:expirationOfPeriod|
| 5:00PM| 2:00|期限の到来した、user_authを削除する|auth:deleteForExpiration;|
| 2:00AM|11:00|通販プロジェクトのshareを受け取った人へのメッセージ送信|mailOrderMessage:send|
| 2:00AM|11:00|大塚メールスクレイピングシートに記載済の内容を取得して、Applicationのデータを更新する|application:updateOtsuka|
| 5:00AM|14:00|↑|↑|
| 9:00AM|18:00|↑|↑|
| 1:00AM|10:00|未集荷になってからn日以上経過したapplicationに、delivery_delayedのwarningを追加する|application:deliveryDelayed|
| 7:30AM|16:30|配送後に数日すぎた人への確認メッセージの送信|delivery:delayMessage ２８|
| 6:00AM|15:00|プロジェクトのshareを受け取った人へのメッセージ送信|projectRemindMessage:send|
| 4:00AM|13:00|標準プロジェクトへの参加が可能になった日にアプリ内メッセージを作成する|application:intervalOverMessages|
