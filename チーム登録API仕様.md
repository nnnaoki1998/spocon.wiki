## 概要
チームのデータを登録するAPI

|  |  |
| ---- | ---- |
| パス | `/team` |
| リクエストメソッド | POST |

## リクエストパラメータ (リクエストボディ: json)
| 項目          | 和名             | 型     | 必須 | 設定内容           | 
| ------------- | ---------------- | ------ | ---- | ------------------ | 
| name          | チーム名         | string | ◯   | team.name          | 
| sport_id      | スポーツID       | int    | ◯   | team.sport_id      | 
| grade_id      | グレードID       | int    | ◯   | team.grage_id      | 
| icon_path     | アイコンのパス   | string | ◯   | team.icon_path     | 
| description   | 説明             | string | ◯   | team.description   | 
| address_state | 活動地の都道府県 | string | ◯   | team.address_state | 
| address_city  | 活動地の市区町村 | string | ◯   | team.address_city  | 

## DB登録
### team
| 項目          | 型     | 必須 | 設定内容                  | 
| ------------- | ------ | ---- | ------------------------- | 
| uuid          | string | ◯   | UUID                      | 
| name          | string | ◯   | リクエストのname          | 
| sport_id      | int    | ◯   | リクエストのsport_id      | 
| grade_id      | int    | ◯   | リクエストのgrage_id      | 
| icon_path     | string | ◯   | リクエストのicon_path     | 
| description   | string | ◯   | リクエストのdescription   | 
| address_state | string | ◯   | リクエストのaddress_state | 
| address_city  | string | ◯   | リクエストのaddress_city  | 