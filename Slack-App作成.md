
https://api.slack.com/apps 
のcreate new appでappを作成する。
その際に、app nameとworkspace決定できる。

そして、その後Basic Informationに遷移すると、

- Add features and functionality：Slack Appに持たせたい機能・関数をaddするところ。初期状態で開いている
- Install your app to your workspace：Slack Appをインストールするためにtokenを発行し、workspaceに追加するところ
- Manage distribution：個人で使う場合には不要。他のworkspaceでも使えるように共有するところ

が出てくる。


- incoming webhookや、slash commandの設定は、Add features~で行う。
- scopeの設定は、Add features~のPermisionで行う。

参照
[Qiita SlackAppの作成方法](https://qiita.com/yuukiw00w/items/94e4495fc593cfbda45c)
