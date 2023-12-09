## 概要
ユーザーのデータを更新するAPI

|  |  |
| ---- | ---- |
| パス | `/user` |
| リクエストメソッド | PATCH |

## リクエストパラメータ (リクエストボディ: json)
| 項目   | 和名             | 型     | 必須 | 設定内容           | 
| ------- | ---------------- | ------ | ---- | ------------------ | 
| name    | ユーザー名         | string |     | user.name          | 
| email   | メールアドレス       | string |     | user.email      | 
| team_id | チームID       | int    |     | user.team_id      | 

## DB更新
### user
| 項目          | 型     | 設定内容                  | 
| ------------- | ------ | ------------------------- | 
| name          | string | リクエストのnameが設定されている場合､name             | 
| email          | string | リクエストのemailが設定されている場合､email          | 
| team_id      | int    | リクエストのteam_idが設定されている場合､team_id      | 