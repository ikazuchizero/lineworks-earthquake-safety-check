# デプロイ・運用リファレンス

対象: `codex/deploy-operator-guide` のGAS版

当日の初回構築は [ADMIN_HANDOVER.md](ADMIN_HANDOVER.md) を使う。この文書は、更新・一時停止・切り戻し・障害調査で必要な情報だけをまとめる。

## 1. コード更新

Cloud Shellで実行する。

```bash
cd ~/gas-repo
git pull --ff-only
npx --yes @google/clasp push -f
```

コード更新後に設定やトリガー間隔を変えた場合だけ、GASエディタで次を実行する。

1. `setupTriggers`
2. `setupCheck`

`src/` は `appsscript.json` と `.gs` ファイルを含む29ファイルを対象にする。`.clasp.json` はスクリプトIDを含むためGitへ追加しない。

## 2. 現行の実行関数

| 関数 | 用途 |
|---|---|
| `checkAndNotifyEarthquake` | 地震取得・判定・フォーム準備・LINE WORKS通知 |
| `writeHourlyHealthCheck` | ヘルスチェック記録とログ整理 |
| `setupCheck` | 設定、シート、フォーム、秘密鍵、トリガーの確認 |
| `connectivityCheck` | LINE WORKSへ確認メッセージを送信 |
| `runSelfTests` | 外部通信なしのロジックテスト |
| `initializeNotificationBaseline` | 初回導入時の既存地震を通知済みにする |
| `setupTriggers` | 地震確認とヘルスチェックの時間主導トリガーを登録 |
| `resetState` | 状態シートを初期化する。通常運用では実行しない |

## 3. 一時停止と再開

通知を止める場合は、GASエディタの「トリガー」で次の2つを削除する。

- `checkAndNotifyEarthquake`
- `writeHourlyHealthCheck`

再開は `setupTriggers` を実行し、その後 `setupCheck` で `triggers` がOKになることを確認する。

`NOTIFY_SCALE` を一時的に変更する場合も、通知条件を変更した事実と元の値を記録する。テスト値 `0` のまま本番運用しない。

## 4. 状態とログの確認

スプレッドシートの次のシートを確認する。

- `地震ログ`: 取得・通知・スキップ・失敗の記録
- `ヘルスチェック`: 成功数、失敗数、スキップ数、正常動作率
- `状態`: 通知済み、UNKNOWN保留、静穏バッチ、送信中、フォーム情報

状態シートは手で編集しない。不正なJSONや途中編集を検出すると処理を停止する。フォーム履歴や通知済み履歴は設定した保持期間・件数上限で整理される。

## 5. 障害調査

### `setupCheck` がNG

- `config_values`: Script Propertiesの必須キーと値を確認する
- `spreadsheet` / `sheets`: `SPREADSHEET_ID` と実行アカウントの権限を確認する
- `form_template`: `FORM_TEMPLATE_ID`、公開対応、メール収集オフを確認する
- `private_key`: `PRIVATE_KEY` がScript Propertiesに登録されているか確認する
- `triggers`: `setupTriggers` を実行する

設定値の確認は `setProperties.gs` の `showPropertyStatus` を使う。値そのものや秘密鍵をログへ出さない。

### LINE WORKSが403になる

1. Botが管理画面へ追加されているか確認する
2. Botが通知先のグループトークへ参加しているか確認する
3. `SERVICE_ACCT` と `BOT_ID` が同じBotの値か確認する
4. `ROOM_ID` が `diagnoseBot` の出力した `channelId` と一致するか確認する
5. `connectivityCheck` を再実行する

`diagnoseBot` は `setProperties.gs` に同梱されている。実行後は秘密情報を含む一時コードを残さない。

### P2PQuakeが429 / 5xxを返す

コードは429と5xxを再試行し、それ以外の4xxは再試行しない。短時間に繰り返す場合は `地震ログ` のHTTPステータスを確認し、`CHECK_INTERVAL_MINUTES` を15/30分のいずれかへ変更して `setupTriggers` を再実行する。

### 同じ地震が二重通知されたように見える

`状態` の通知済み・送信中・発生時刻キーと、`地震ログ` の `attempt` を確認する。送信後の状態保存失敗では、通知取りこぼしを避けるため再送されることがある。

### ベースラインが拒否される

`initializeNotificationBaseline` はトリガーが登録済みの場合に拒否される。トリガーを削除してベースラインを実行し、間を空けず `setupTriggers` を実行する。

## 6. 反映前後の確認

反映前:

```bash
git branch --show-current
git log -1 --oneline
npm test
```

Nodeテストは `46/46 passed` になることを確認する。

反映後:

1. `setupCheck`
2. 設定変更がある場合は `setupTriggers`
3. 必要に応じて `connectivityCheck`
4. 1時間後に `ヘルスチェック` を確認

## 7. 公式リファレンス

- [Google clasp](https://github.com/google/clasp)
- [Apps Scriptのclaspガイド](https://developers.google.com/apps-script/guides/clasp)
- [Apps Scriptのクォータ](https://developers.google.com/apps-script/guides/services/quotas)
- [LINE WORKS Bot API](https://developers.worksmobile.com/jp/docs/bot-api)
- [LINE WORKS Bot管理](https://help.worksmobile.com/ja/admin-guides/manage-service/bot/)

この文書にない動作を推測して本番設定を変更しない。コードとGAS実行ログで確認できない場合は、変更せずに停止する。
