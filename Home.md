Welcome to the push-messenger wiki!

## MongoDBのコレクション(テーブル)定義
### 凡例
* 論理コレクション名 : 物理コレクション名
** 論理プロパティ名1 : 物理プロパティ名1
** (以下繰り返し)

###コレクション定義
* ユーザコレクション : USERS
** ユーザID : _id
** ユーザ名(ログインID) : user_name
** パスワード : password

* メッセージコレクション : MESSAGE_XXX (XXXの部分にハッシュ値が入る)
** 部屋ID : XXX
** ユーザID: user_id (USERS._idと同値)
** メッセージ: message
