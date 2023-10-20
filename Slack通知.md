- incoming webhookでやっているパターンと、user tokenでやっているパターン(rollbarだけ)と、もっと高度な連携(github)がある

## #project-otonari-trans
- https://mkt-apps.slack.com/services/BJD6YMK97
- 本番の取引ログ&不正リクエストログ (あんまり見なくていいが、調査時に便利)

## #project-otonari-sms
- https://mkt-apps.slack.com/services/BDBD3054N
- 存在しない形式だが許容されている形式の電話番号宛のSMS (SMS来ない問い合わせ時に使うのだが、最近は不要?)

## #project-otonari-stg
- https://mkt-apps.slack.com/services/BED979N1X
- STGの取引ログ&不正リクエストログ

## #project-otonari
- https://mkt-apps.slack.com/services/B01D772PS69
- Rollbar -- 例外等
  - user token https://rollbar.com/otonari/otonari-api/settings/notifications/slack/
  - webhook url の使用も可能だが、user token を使用すると、どのチャンネルに通知できるか指定ができるため、現状は user token を使用している
- Papertrail （アプリログ）
  - incoming webhook https://papertrailapp.com/alerts to https://hooks.slack.com/services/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
- Heroku -- 本番のdeploy
  - incoming webhook to https://hooks.slack.com/services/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

## #project-otonari-git
- GitHub -- もろもろ
  - 他とは大幅に違って、botが一元的に管理してくれる try `/github` on slack
- Circle CI -- テスト失敗時に通知
  - 従来incoming webhookで設定していたが、今は違うらしい https://zenn.dev/tachibanayu24/articles/fa5ef194242120
  - が、とりあえず、従来どおりの方法も消さない限りは有効である模様
- Heroku -- 開発環境のdeploy

## #heroku-status
- herokuのサービスダウン等をメールで受信してSlackに流している
