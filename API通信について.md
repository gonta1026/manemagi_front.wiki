- pageで通信をするのではなく、`src/reducks/services/User.ts`のアクションを介して通信をしてください。
- グローバルステートを登録する場合は`src/reducks/modules/Post.ts`の`extraReducers`を介して行ってください。
- redux実装における参考コミットファイル`https://github.com/gonta1026/manemagi_front/commit/7078d46ed337b30fb129fb168ea4f610f4e1c842`
- バックエンドをRailsで行われているためsnakeCaseとCamelCaseの変換を`src/network/ApiClient.ts`で行われています。

