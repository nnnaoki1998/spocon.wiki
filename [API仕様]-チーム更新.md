## 概要
チームのデータを更新するAPI

|  |  |
| ---- | ---- |
| パス | `/team` |
| リクエストメソッド | PATCH |

## リクエストパラメータ (リクエストボディ: json)
| 項目          | 和名             | 型     | 必須 | 設定内容           | 
| ------------- | ---------------- | ------ | ---- | ------------------ | 
| name          | チーム名         | string |     | team.name          | 
| sport_id      | スポーツID       | int    |     | team.sport_id      | 
| grade_id      | グレードID       | int    |     | team.grage_id      | 
| icon_path     | アイコンのパス   | string |     | team.icon_path     | 
| description   | 説明             | string |     | team.description   | 
| address_state | 活動地の都道府県 | string |     | team.address_state | 
| address_city  | 活動地の市区町村 | string |     | team.address_city  | 

## DB更新
### team
| 項目          | 型     | 設定内容                  | 
| ------------- | ------ | ------------------------- | 
| name          | string | リクエストのnameが設定されている場合､name          | 
| sport_id      | int    | リクエストのsport_idが設定されている場合､ sport_id     | 
| grade_id      | int    | リクエストのgrage_idが設定されている場合､grage_id      | 
| icon_path     | string | リクエストのicon_pathが設定されている場合､icon_path     | 
| description   | string | リクエストのdescriptionが設定されている場合､description   | 
| address_state | string | リクエストのaddress_stateが設定されている場合､address_state | 
| address_city  | string | リクエストのaddress_cityが設定されている場合､address_city  | 