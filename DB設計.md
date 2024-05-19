# 設計が必要な DB 一覧
* ユーザ DB
  * ユーザのログインに利用
* キャラクターシート DB
  * キャラクターシート管理に利用
* 画像保存 DB
  * キャラクターシートに紐づけされる画像の保存に利用

# 各DBの設計
## ユーザDB
* e-mail-address（string） - Google Authentication で取得
  * sheetIds(list) - 所持しているシートのID一覧, 時系列で表示
  * password - ログイン用のパスワード

## キャラクターシート
* sheetId(string) - ランダム生成
  * created_at(date-time) - 作成時間
  * data(dict) - キャラクターのデータ
  * image(string/url) - 画像のURL
  * imageId(string) - 画像のId, 削除用

## 画像
* imageId.png(string) - ランダム生成
  * meta_data
    * sheetId(string) - 正味いらんやろ


