# 本番反映チェックシート

対象: 既存のGAS本番環境へ、改修済みコードを反映する当日

初回構築は [ADMIN_HANDOVER.md](ADMIN_HANDOVER.md)、更新・障害対応は [DEPLOY_OPERATOR.md](DEPLOY_OPERATOR.md) を使う。この文書は当日の順番だけを示す。

## 1. 反映前に決めること

- 本番GASプロジェクトURL
- 本番Googleアカウント
- 通知先ルームと `ROOM_ID`
- 反映するコミット
- 作業担当と連絡先

## 2. 反映前チェック

Cloud Shell:

```bash
test -d "$HOME/gas-repo" && echo "gas-repo: OK" || echo "gas-repo: MISSING"
cd "$HOME/gas-repo"
git branch --show-current
git log -1 --oneline
git status --short --untracked-files=no
git pull --ff-only
npm test
grep '"scriptId"' .clasp.json
grep '"rootDir"' .clasp.json
```

確認:

- `~/gas-repo` が存在する（`MISSING` なら初回構築。このチェックシートは使わない）
- ブランチが `codex/deploy-operator-guide`
- `git status --short --untracked-files=no` が空。`?? .clasp.json` は未追跡の設定ファイルであり、Gitへ追加しない。`src/setProperties.gs` だけ変更されていたら `git checkout -- src/setProperties.gs` で戻す
- `npm test` が `47/47 passed`
- `src/` が29ファイル
- `.clasp.json` の `scriptId` が、既存GASのURL `https://script.google.com/d/<scriptId>/edit` の値と一致する。`rootDir` は `src`。一致しなければ push しない
- 本番の通知条件と変更内容を記録済み

## 3. GASへ反映

```bash
npx --yes @google/clasp push -f
```

`clasp push` はローカルの内容でGAS側を置き換える。`-f` はリモートの `appsscript.json` も強制的に上書きする。

反映後、GASエディタで次の順に実行する。

1. `setupTriggers`（今回の既定間隔変更を反映）
2. `setupCheck`（`triggers` を含めてすべてOK）
3. `runSelfTests`（すべて成功）
4. `connectivityCheck`（通知テストが必要な場合だけ）

`setProperties.gs` がGASエディタへ再表示された場合は、`SETUP_VALUES` の秘密値が空であることを確認してGAS側から削除する。更新時に `setAllProperties` は実行しない。

## 4. ベースラインが必要な場合だけ

通常のコード更新ではベースラインを実行しない。今回の既定間隔変更を反映する場合も不要で、既存の通知済み状態をそのまま引き継ぐ。

初回導入または状態を引き継がない新規環境で、現在APIが返す地震を通知済みにしたい場合だけ実行する。

1. 稼働中のトリガーがあれば先に削除する（`initializeNotificationBaseline` はトリガー登録中は拒否される）
2. `NOTIFY_SCALE` が本番値になっていることを確認する
3. `initializeNotificationBaseline` を実行する
4. 間を空けず `setupTriggers` を実行する
5. `setupCheck` で `triggers` がOKになることを確認する

既存トリガーを残したまま実行する必要がある場合だけ、`ALLOW_BASELINE_WITH_TRIGGERS=true` を一時設定する。

## 5. 反映後の確認

| 時期 | 確認場所 | 期待 |
|---|---|---|
| 直後 | `setupCheck` | すべてOK |
| 直後 | `runSelfTests` | すべて成功 |
| 1時間後 | `ヘルスチェック` | 新しい記録が追加される |
| 次回の地震確認後 | `地震ログ` | 実行結果が記録される |

## 6. 切り戻し

1. GASエディタの「トリガー」で `checkAndNotifyEarthquake` と `writeHourlyHealthCheck` を削除する
2. 通知停止を関係者へ連絡する
3. [DEPLOY_OPERATOR.md](DEPLOY_OPERATOR.md) の状態・ログ確認を行う
4. Cloud Shellで復旧コミットを取得して確認する

```bash
cd ~/gas-repo
git fetch origin
git checkout <復旧コミット>
npm test
npx --yes @google/clasp push -f
```

5. GASエディタで `setupTriggers` → `setupCheck` の順に実行して再開する

## 7. 完了記録

```text
GASプロジェクトURL:
反映コミット:
実行アカウント:
通知先:
反映日時:
担当者:
```

## 根拠

- [Google clasp](https://github.com/google/clasp)
- [Apps Scriptのclaspガイド](https://developers.google.com/apps-script/guides/clasp)
- [LINE WORKS Bot API](https://developers.worksmobile.com/jp/docs/bot-api)
