# PowerPlatform-PowerAutomate-Dataverse-GetInstanceUrl

環境 URL (Environment URL / Instance URL) を Power Automate クラウドフローで取得する

---

フローを実行している環境の URL (例: `https://org12345678.crm7.dynamics.com`) を返します。Dataverse の行へのリンクも作成できます。ほかのフローから子フローとして呼び出せます。

## パッケージ

| ファイル | 内容 |
|---|---|
| `Solutions/GetInstanceUrl_1_0_0_0.zip` | ソリューション `GetInstanceUrl` (アンマネージド)。通常はこちらを使う |
| `Solutions/src/` | 上のソリューションのソース。`pac solution pack` でパッケージに戻せる |
| `Flows/GetInstanceUrl_20250117005856.zip` | 以前の単体のフロー。ユーザーの行を 1 件読み込んで URL を求める |

ソリューションには、次の 2 つのフローが含まれています。

| フロー | 内容 |
|---|---|
| `GetInstanceUrl` | 環境の URL を返す子フロー |
| `GetInstanceUrlSample` | 子フローの呼び出し方のサンプル |

![以前の単体のフロー](Images/Flow01.png)

## 導入の手順

Microsoft Dataverse のある環境が必要です。Dataverse コネクタはプレミアムコネクタのため、対応するライセンスが必要です。

1. インポート先の環境に、Microsoft Dataverse の接続を作ります。
2. `Solutions/GetInstanceUrl_1_0_0_0.zip` をインポートし、接続参照に接続を割り当てます。
3. 2 つのフローがオンになっていることを確認します。

## 使い方

ソリューションの中のフローに [子フローの実行] アクションを追加し、`GetInstanceUrl` を選びます。

### 入力

行へのリンクが不要なときは、どちらも省略できます。

| 名前 | 内容 |
|---|---|
| `Table` | テーブルの論理名。例: `account` |
| `Id` | 行の ID |

### 出力

| 名前 | 内容 |
|---|---|
| `url` | 環境の URL。末尾に `/` は付かない |
| `recordurl` | 行へのリンク。`Table` と `Id` の両方を指定したときだけ値が入る |
| `organizationid` | Dataverse の組織 ID |
| `environmentid` | Power Platform の環境 ID |
| `message` | 失敗したときの理由。成功したときは空 |

`recordurl` は、次の形式になります。行が存在するかどうかは確認しません。

```text
https://org12345678.crm7.dynamics.com/main.aspx?pagetype=entityrecord&etn=account&id=<行の ID>
```

### 仕組み

テーブル `組織` (`organizations`) から ID の列だけを読み取り、行の `@odata.id` に含まれるホスト名から URL を作成します。ユーザーの情報は読み取りません。

環境 ID だけが必要なときは、接続を使わずに次の式で取得できます。

```text
workflow()?['tags']?['environmentName']
```

### 失敗したとき

組織の行を読み取れないときは、子フローが状態コード 400、`message`、`environmentid` を返し、呼び出し元の [子フローの実行] も失敗します。接続に使ったアカウントのセキュリティロールを確認してください。
