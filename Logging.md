Monologのlog levels
- DEBUG
- INFO 正常な情報
- NOTICE 警告するほどではないが、注意を要する情報
- WARNING 警告
- ERROR エラー, 例外発生
- CRITICAL 起きてはならないエラー

指定できるENVは3つある.
- LOG_LEVEL (default: info)
- LOG_DB_LEVEL (default: warn, つまりinfoとnoticeは捨てる)
- LOG_NET_LEVEL (default: warn, つまりinfoとnoticeは捨てる)

- 本番
    - 平時は指定せず、デフォルトとする

- STG
    - debugとかを指定して、あれこれ見れるようにする