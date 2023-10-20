# STG環境 (masterブランチ)
https://otonari-api.herokuapp.com/

# PR環境
https://otonari-api-pr-xxx.herokuapp.com/ (xxx部分は数字, どんどん変わる)

DBは、各環境、別々です。
PR作成時にインスタンス(AP, DB)は新規で作成されます。
STGでは、masterにマージしたあとDBのマイグレーションが必要であれば、手動で実行しないといけません。
