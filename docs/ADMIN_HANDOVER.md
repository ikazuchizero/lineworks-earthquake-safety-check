# 当日手順（実行者はこれだけ見る）

所要60分の目安。上から順に実行し、✅ が出たら次へ。更新・停止・障害調査は [DEPLOY_OPERATOR.md](DEPLOY_OPERATOR.md) を見てください。

控える値: `ROOM_ID` / スプレッドシートID / フォームテンプレートID / GAS プロジェクトURL

## 1. LINE WORKS（15分）
1. <https://admin.worksmobile.com/> → **サービス** → **Bot** → **Bot追加**（Bot詳細で使用権限「すべて」・公開設定「公開」）
2. Talk で**グループトーク**を作成 → **招待** → **Bot** タブ → 対象を追加 → ✅ ルームのメンバーに Bot が見える

## 2. Google 準備（5分）
1. <https://script.google.com/home/usersettings> で「Google Apps Script API」を**オン**
2. <https://sheets.new> で新規作成 → URL の `/d/` と `/edit` の間を控える
3. フォームのテンプレートを作成 → 編集URL の `/d/` と `/edit` の間を控える（回答 → メールアドレス収集は**オフ**）→ ✅ 値が2つ控えられた

## 3. プログラム反映（10分）

<https://shell.cloud.google.com/> を開き、黒い入力欄で1行ずつ実行。

```bash
cd ~
git clone -b codex/deploy-operator-guide https://github.com/ikazuchizero/lineworks-earthquake-safety-check.git gas-repo
cd ~/gas-repo && mkdir -p /tmp/gas_backup && cp -r src/. /tmp/gas_backup/
npx --yes @google/clasp login --no-localhost
```

- 表示された URL を開いて許可 → **ブラウザのURLをコピー** → ターミナルに貼り付けて Enter

```bash
npx --yes @google/clasp create-script --title "LINE WORKS 地震安否確認Bot" --type standalone --rootDir src
cp /tmp/gas_backup/appsscript.json src/appsscript.json
if [ -f src/Code.gs ] && grep -q "function myFunction" src/Code.gs; then rm src/Code.gs; fi
npx --yes @google/clasp push -f
```

✅ `Pushed 29 files.` と `https://script.google.com/d/.../edit` が出る → URL を控える

## 4. 設定値（10分）
1. エディタで **`setProperties.gs`** を開き、`SETUP_VALUES` を書き換える（`ROOM_ID` は空のまま）

```js
const SETUP_VALUES = {
    SPREADSHEET_ID: "控えたID",
    CLIENT_ID: "Developer Consoleの値",
    CLIENT_SECRET: "同",
    SERVICE_ACCT: "同",
    BOT_ID: "同",
    ROOM_ID: "",
    MAINTENANCE_ROOM_ID: "",
    PRIVATE_KEY: "-----BEGIN PRIVATE KEY-----MIIE...-----END PRIVATE KEY-----",
    NOTIFY_SCALE: "45",
    FORM_TEMPLATE_ID: "控えたテンプレートID",
};
```

2. **Ctrl+S** → 関数で **`setAllProperties`** → 実行
3. **`diagnoseBot`** を実行 → `- 1234567890 | ルーム名` の**数字**が `ROOM_ID`
4. `SETUP_VALUES` の `ROOM_ID` に入れて、もう一度 **`setAllProperties`**（`showPropertyStatus` で過不足を確認できる）→ ✅ ログの「設定したキー」に `ROOM_ID` が含まれる
5. GASエディタで `setProperties.gs` を削除する
6. Cloud Shell側にも秘密鍵を残さない。

```bash
cd ~/gas-repo
git checkout -- src/setProperties.gs
git status --short
```

## 5. 動作確認（5分）
| 関数 | 期待 |
|---|---|
| `setupCheck` | `triggers` 以外が `OK` |
| `connectivityCheck` | `LINE WORKS HTTP=201` とトーク着信（保守用があれば両方） |
| `runSelfTests` | `セルフテスト: すべて成功` |

## 6. 開始と後片付け（10分）
1. ⚙プロジェクトの設定 → スクリプト プロパティ → `NOTIFY_SCALE` が本番値か確認（`0` はテスト用）
2. 過去の地震を通知したくない場合だけ `initializeNotificationBaseline` → `初回ベースライン登録: N件`
3. ベースラインを実行した場合は**そのまま**、実行しない場合は直ちに `setupTriggers` → `…（15分ごと）`
4. `setupCheck` → `セットアップ確認: すべてOK`
5. 1時間後に `ヘルスチェック` シートへ新しい行が追加され、トリガー一覧に2つの時間主導トリガーがあることを確認 → ✅ 稼働

## 詰まったとき
| 画面の文字 | 対処 |
|---|---|
| `User has not enabled the Apps Script API` | 手順2-1。数分待って再実行 |
| ログインで `localhost` に接続できない | 正常。許可後のブラウザURLをコピーして貼る |
| `Project file already exists.` | `npx --yes @google/clasp push -f` のみ |
| `CLIENT_ID未設定` | 手順4-2 を実行したか（保存だけでは反映されない） |
| `LINE WORKS HTTP:403` | 手順1の Bot追加・使用権限・公開設定・招待を確認 |
| `NG triggers` | 手順6-3 を実行 |
| `channels HTTP=200` で一覧が空 | Bot がルームに入っていない（手順1-2） |
