参照
- [slack公式ドキュメント](https://api.slack.com/methods/users.list)
- [Qiita Slackユーザ情報取得してCSVに書き出し](https://qiita.com/hiroyky/items/5d780f27b893947559f5)
- [Qiita SlackAPI推奨Tokenについて](https://qiita.com/ykhirao/items/3b19ee6a1458cfb4ba21)
- [Slack-Web-APIで遊ぼう](https://doruby.jp/users/whale/entries/Slack-Web-API-%E3%81%A7%E3%81%82%E3%81%9D%E3%81%BC)
- [ユーザ情報の取得](https://qiita.com/dbgso/items/a95a3364d9a8c67f3387)

ユーザー情報を取得するためには、slackAPIのOAuth&Permissionsのscopesでuser:readの権限を持たせる必要がある。
また、権限を変更すれば、アプリを再インストールする必要がある。

これらを参考にして,DBの定義や,artisanコマンドを作成していく