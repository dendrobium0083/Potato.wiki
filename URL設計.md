| 機能 | メソッド | URL |
| ------------- | ------------- | ------------- |
| Topページ  | get  | /  |
|ユーザ登録  | post  | /signup  |
| 認証  | post  | /signin  |
| プロフィール  | get  | /{login_id}  |
| 投稿検索  | get  | /post?q={検索文字列}  |
| 投稿  | post  | /post  |
| 投稿いいね  | post  | /post/{post_id}/good  |
| 投稿いいね一覧   | get  | /post/{post_id}/good  |
| 投稿コメント  | post  | /post/{post_id}/comment  |
| 投稿コメント返信  | post  | /post/{post_id}/comment/{commet_id}  |
| 投稿コメントいいね  | post  | /post/{post_id}/comment/{commet_id}/good  |
| 投稿コメントいいね一覧  | get  | /post/{post_id}/comment/{commet_id}/good  |