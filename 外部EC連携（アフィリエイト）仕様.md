# 流れ
- WebViewで https://api.otonari.love/ext/XXX を開く, これは静的なHTML
- 上記HTML内のJSにより、認証情報付きで `POST https://api.otonari.love/ext/gw/XXX` すると、ランダム生成なtokenが生成される
- `GET https://api.otonari.love/ext/gw/XXX?token={token}` すると、DBに登録している遷移先に?ott=付きでリダイレクトされる  
  _（上記2ステップは、もともとは一体で、query stringにtokenを露出させることなく、api.otonari.loveドメイン上のCookieを設定していたのだが、iOSの場合扱えないので、上記仕様に変更）_
- 外部サイトのランディングページに貼り付けてある https://otonari.love/ext/l.js により、query stringに含まれるott値を取得して、JSにより外部サイトのドメイン上のOTCというCookie(期限なし=ブラウザを閉じると消える)を設定する
- 外部サイトのコンバージョンページに貼り付けてある https://otonari.love/ext/c.js#XXX により、OTC Cookieを読み出して `POST https://otonari.love/ext/cv/XXX` することで、コンバージョンが記録される

# 拡張
- WebViewを開くタイミングあたりで?foo=bar的なパラメータを付与すると、LPへの遷移時に引き継ぐ (tokenやottというキーは不可)
- コンバージョン時、c.js?foo=bar#XXXというようにパラメータを付与すると、コンバージョン記録に保存される (申し込み番号や商品IDを想定)

# 制約事項
- 外部サイトのランディングページが、画面描画せずにいきなり別URLに遷移し、かつ、ottパラメータを捨てるような仕様だった場合は、動作しない
- 外部サイトのランディングページとコンバージョンページのドメインが異なると、動作しない