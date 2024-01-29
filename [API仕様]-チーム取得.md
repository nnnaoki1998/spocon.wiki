## 概要
チームを取得するAPI

|  |  |
| ---- | ---- |
| パス | `/team/{id}` |
| リクエストメソッド | GET |

## レスポンス (json)
team.id = `パスの{id}`のteamレコードの情報をレスポンス
| 項目          | 型     | 必須 | 設定内容                        | 
| ------------- | ------ | ---- | ------------------------------- | 
| id            | int    | ◯   | team.id                         | 
| uuid          | string | ◯   | team.uuid                       | 
|      name     | string | ◯   | team.name                       | 
| icon_path     | string | ◯   | team.icon_path                  | 
| description   | string | ◯   | team.description                | 
| address_state | string | ◯   | team.address_state              | 
| address_city  | string | ◯   | address_state.address_city      | 
| sport_name    | int    | ◯   | team.sport_idに紐づくsport.name | 
| grade_name    | int    | ◯   | team.grade_idに紐づくgrade.name | 