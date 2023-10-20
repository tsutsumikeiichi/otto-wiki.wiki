- otonariとTポイント会員の紐付けを行いたい
- CCC側のルール上、otonariがTポイント会員のIDを直接扱うことはできない
- otonariとしても、otonariの会員ID(OPEN ID)を直接CCCに提供するのは避けたい
- otonari側で、会員毎にユニークなコード(link code)を生成し、このコードで両社のDBを紐付ける

- `POST /api/v1/users/{user}/link/ccc` にアクセスすると、遷移先URLを含むJSONが帰ってくる
- このURLには署名(APIのクライアント署名と同じ仕様)が含まれており、改ざんはできない
- これをWebViewで開く
- CCC側では、改ざんされていないことを検証する
- 連携処理が完了した後、 CCC側から `POST https://api.otonari.love/api/v1/links` により通知
  - 初回であれば、このタイミングでkaiの付与を実行
- 解除処理の場合は POSTメソッドではなくDELETEメソッド
- その後、 https://api.otonari.love/link/complete に遷移する
- 一応ファイルも存在しているが、アプリの処理により、このURLに遷移する際に、WebViewが閉じられる

- 連携済み、未連携のステータスについては、otonari、CCCの両方で保持している
- 自動的にステータスを同期する仕組みはない

# ポイント付与、精算
- 月末締めで、CCC側から、付与一覧が送られてくる
- こちらで確認してOK連絡すると、請求書が送られてくる
- 付与一覧とあわせて、エラー一覧も届くので、エラーだった人に対しては、「連携解除、再度正しい番号での連携」を依頼する必要あり


# 本番URL
- https://tpoint-cp.jp/otonari/entry/input
- https://tpoint-cp.jp/otonari/entry/disconnect

# テスト環境
- https://dev.tpoint-cp.jp/otonari/entry/input
- https://dev.tpoint-cp.jp/otonari/entry/disconnect

↑CCC都合により、つながらなくなっているかも

# CCC宛に共有した資料
https://docs.google.com/document/d/10dfoc7wXWJZ4pB06LhOPDdBcdBMtL3MWfLZ_3dHGKhw/edit#heading=h.9dzuys7y78j3
