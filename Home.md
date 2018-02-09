Welcome to the Diary wiki!

## API

- これらのAPIは全て非公開APIで、サインインを除いて全て認証が必要です。
- 認証にはセッションを採用しています。
- セッションIDはサインインが成功した際に付与され、サインアウトすると破棄されます。
- GET以外のレスポンスデータは基本的にHTTPレスポンスコードのみとします。
- データの追加・更新のレスポンスデータは、追加・更新後(最新版)のデータを返します。

### Index

- [Endpoints](#endpoints)
  * [Authentication](#authentication)
  * [User](#user)
  * [Diary](#diary)
  * [Comment](#comment)
- [Request Objects](#request-objects)
  * [Create User Object](#req-create-user-object)
  * [User Object](#req-user-object)
  * [Diary Object](#req-diary-object)
  * [Comment Object](#req-comment-object)
- [Response Objects](#response-objects)
  * [Message Object](#message-object)
  * [User Object](#user-object)
  * [Diary Object](#diary-object)
  * [Comment Object](#comment-object)

### Endpoints
<a name="endpoints"></a>

*example*

> **カテゴリ**
>
> - HTTP_METHOD `/path/to/endpoint` RequestObject => ResponseObject (APIの表示)
>   * 👉 説明の文章
>   * 📝 備考欄

#### Authentication
<a name="authentication"></a>

- POST `/api/signin` JSON:SigninObject => None
  * 👉 サインイン
- POST `/api/signout` => None
  * 👉 サインアウト

#### User
<a name="user"></a>

- POST `/api/users` JSON:CreateUserObject => JSON:UserObject
  * 👉 ユーザの追加
  * 📝 ユーザの追加のプロセスがまだはっきり決まっていない。（管理者のみが追加できるのか、誰でも追加できるのか）
- GET `/api/users` => JSON:[]UserObject
  * 👉 ユーザ一覧
- ~GET `/api/users/me` => JSON:UserObject~
  * 👉 サインインしているユーザ（自分自身）の情報を取得
- GET `/api/users/:login_id` => JSON:UserObject
  * 👉 任意のユーザの情報をログインIDから取得
- ~PUT `/api/users/me` JSON:UserObject => JSON:UserObject~
- PUT `/api/users/:login_id` JSON:UserObject => JSON:UserObject
  * 👉 ユーザのデータを更新
  * 📝 サインインしているユーザ（自分自身）のみ
- ~PUT `/api/users/me/avatar` BLOB:*.jpg => JSON:UserObejct~
- PUT `/api/users/:login_id/avatar` BLOB:*.jpg => JSON:UserObejct
  * 👉 ユーザのアイコンを更新
  * 📝 サインインしているユーザ（自分自身）のみ
- DELETE `/api/users/me` => None
  * 👉 サインインしているユーザ（自分自身）のアカウントを削除
- DELETE `/api/users/:login_id` => None
  * 👉 任意のユーザアカウントを削除（ログインID指定）
  * 📝 管理者のみ

#### Diary
<a name="diary"></a>

- POST `/api/diaries` JSON:DiaryObject => JSON:DiaryObject
  * 👉 サインインユーザから日報を投稿
- GET `/api/diaries` => JSON:[]DiaryObject
  * 👉 すべての日報を取得
  * 📝 デフォルトで新着10件
- GET `/api/diaries/:diary_id` => JSON:DiaryObject
  * 👉 任意の日報を取得
- PUT `/api/diaries/:diary_id` => JSON:DiaryObject
  * 👉 任意の日報を更新
  * 📝 サインインユーザが書いた日報のみ更新できる
- DELETE `/api/diaries/:diary_id` => None
  * 👉 任意の日報を削除
  * 📝 サインインユーザが書いた日報のみ削除できる

#### Comment
<a name="comment"></a>

- POST `/api/diaries/:diary_id/comments` JSON:CommentObject => None
  * 👉 任意の日報にコメントを投稿
  * 📝 WebSocket APIから自分が投稿したコメントが流れます。
- GET `/api/diaries/:diary_id/comments` => JSON:[]CommentObject
  * 👉 任意の日報につけられた全てのコメントを取得
- GET `/api/diaries/:diary_id/comments/:comment_id` => JSON:CommentObject
  * 👉 任意のコメントをコメントIDから取得
- PUT `/api/diaries/:diary_id/comments/:comment_id` JSON:CommentObject => None
  * 👉 任意のコメントを更新
  * 📝 サインインユーザが書いた日報のみ更新できる
  * 📝 WebSocket APIから自分が更新したコメントが流れます。
- DELETE `/api/diaries/:diary_id/comments/:comment_id` => None
  * 👉 任意のコメントを削除
  * 📝 サインインユーザが書いた日報のみ削除できる
  * 📝 WebSocket APIから自分が削除したコメントのイベントが流れます。

### Request Objects

- :memo: 更新(PUT)する際は、更新したい要素のみで送信できます。

**CreateUserObject**
<a name="req-create-user-object"></a>

```javascript
{
  "login": String,  // GitHubのログインID
  "name": String,  // ユーザ表示名
  "access_token": String,
  "password": String,
}
```

**UserObject**
<a name="req-user-object"></a>

```javascript
{
  "name": String,
  "access_token": String,
  "password": String,
}
```

**DiaryObject**
<a name="req-diary-object"></a>

```javascript
{
  "title": String,
  "body": String,
}
```

**CommentObject**
<a name="req-comment-object"></a>

```javascript
{
  "body": String
}
```

### Response Objects
<a name="response-objects"></a>

**MessageObject**
<a name="message-object"></a>

```javascript
{
   "message": String
}
```

**UesrObject**
<a name="user-object"></a>

```javascript
{
  "id": Int,  // User ID
  "login": String,  // Login ID (GitHubのログインIDと同じになります)
  "avatar_uri": String // アイコンのURL
  "admin": Boolean  // 管理者かそれ以外
}
```

**DiaryObject**
<a name="diary-object"></a>

```javascript
{
  "id": Int,  // Diary ID
  "author": UserObject,  // 日報を書いた人
  "title": String,  // 日報のタイトル
  "body": String,  // 日報の本文
  "create_at": DateTime,  // 作成日時
  "last_update_at": DateTime,  // 最終更新日時
  "comments": []CommentObject
}
```

**CommentObject**
<a name="comment-object"></a>

```javascript
{
  "id": Int,  // Comment ID
  "diary_id": Int,  // コメントを付けた日報のID
  "author": UserObject,  // コメントを書いた人
  "body": String,  // コメントの本文
  "create_at": DateTime,  // 作成日時
  "last_update_at": DateTime  // 最終更新日時
}
```
