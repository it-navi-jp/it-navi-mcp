# it-navi MCP サーバー

AI アシスタントから、製品のサポート終了日（EOL）・CVE と、クラウド・SaaS の障害情報を検索できる、読み取り専用のリモート MCP サーバーです。国内のサービスの障害情報にも対応しています。

[English](#english)

このリポジトリには、接続の設定例と使い方を置いています。サーバーのソースコードは含みません。

## できること

- 「今、障害が起きているサービスはありますか」（無料）
- 「Slack の直近7日の障害を一覧にしてください」（無料）
- 「PostgreSQL 14 のサポートはいつ終わりますか」（PRO）
- 「90日以内に期限を迎える OS を教えてください」（PRO）

## 始め方

1. [EOL Manager に会員登録](https://eolmanager.it-navi.com/login/)（無料）をして、ログインします。
2. [アカウントのページ](https://eolmanager.it-navi.com/account/#mcp)の「MCP サーバ」で、API キーを発行します。キーは、発行した直後の1回だけ表示します。
3. 利用する AI アシスタントに、接続先と API キーを設定します。

| 項目 | 値 |
|---|---|
| 接続先 | `https://mcp.it-navi.com/mcp` |
| 通信方式 | Streamable HTTP |
| 認証 | `Authorization: Bearer <API キー>` |

リクエストのヘッダー（Authorization）を設定できる MCP クライアントで利用できます。OAuth だけに対応するクライアントでは利用できません。

### Claude Code

```bash
claude mcp add --transport http it-navi https://mcp.it-navi.com/mcp --header "Authorization: Bearer <API キー>"
```

### 設定ファイル（.mcp.json）

[examples/mcp.json](examples/mcp.json) を、プロジェクトに `.mcp.json` という名前で置きます。API キーは環境変数 `IT_NAVI_API_KEY` から読み込むため、ファイルを共有してもキーは漏れません。

```json
{
  "mcpServers": {
    "it-navi": {
      "type": "http",
      "url": "https://mcp.it-navi.com/mcp",
      "headers": { "Authorization": "Bearer ${IT_NAVI_API_KEY}" }
    }
  }
}
```

API キーを、リポジトリや Issue に書き込まないでください。

## ツールの一覧

| ツール | 利用できる人 | 内容 |
|---|---|---|
| `status_current` | 会員（無料） | サービスの現在の状態と、影響が出ているサービス |
| `status_incidents` | 会員（無料） | 障害とメンテナンスの記録 |
| `status_list_services` | 会員（無料） | 障害情報の対象になっているサービスの一覧 |
| `eol_search_products` | PRO・組織 | 製品の検索と、製品ごとの次の期限 |
| `eol_get_product` | PRO・組織 | 1つの製品の、バージョンごとのサポート期限 |
| `eol_upcoming_deadlines` | PRO・組織 | 指定した日数以内に期限を迎える製品 |
| `eol_recent_changes` | PRO・組織 | 期限や最新バージョンの変更履歴 |
| `cve_for_product` | PRO・組織 | 製品に関係する CVE（直近120日） |
| `cve_get` | PRO・組織 | CVE の番号からの検索 |
| `my_watchlist` | PRO | 自分のウォッチと、それぞれの次の期限 |
| `org_watchlist` | 組織 | 参加している組織のウォッチと、それぞれの次の期限 |

すべてのツールは、データの読み取りだけを行います。

## 料金と回数

- 障害情報は、会員登録だけで1日300回まで無料で利用できます。
- PRO・組織・Status Board の Team は、1日3,000回まで利用できます。
- 料金は [EOL Manager のプラン](https://eolmanager.it-navi.com/upgrade/)と [Status Board のプラン](https://status.it-navi.com/plan/)に記載しています。2つは別の契約です。

## データの取得元

- サポート期限: [endoflife.date](https://endoflife.date/) と、提供元の公式ページ
- CVE: NVD と、CISA の KEV カタログ
- 障害情報: 各サービスの公式ステータスページ

値の取得と反映に、生成 AI は使っていません。

## 関連するページ

- [EOL Manager の MCP サーバの使い方](https://eolmanager.it-navi.com/mcp/)
- [障害情報の MCP サーバの使い方](https://status.it-navi.com/mcp/)
- [利用規約](https://eolmanager.it-navi.com/terms/)・[プライバシーポリシー](https://eolmanager.it-navi.com/privacy/)
- MCP Registry の登録名: `com.it-navi/eol-status`

ご質問や不具合の報告は、このリポジトリの Issue か contact@it-navi.com までお寄せください。

## English

A read-only remote MCP server for end-of-life dates, CVEs, and SaaS/cloud incident status, including Japanese services. This repository contains setup examples only, not the server source code.

- **Endpoint**: `https://mcp.it-navi.com/mcp` (Streamable HTTP)
- **Authentication**: send `Authorization: Bearer <API key>`. Create a free account, then issue a key on the [account page](https://eolmanager.it-navi.com/account/#mcp). OAuth is not supported.
- **Free**: incident status tools (`status_*`), up to 300 calls per day.
- **Paid**: EOL and CVE tools require the PRO plan or an organization contract.
- **Language**: tool descriptions and most text values are in Japanese. Dates use YYYY-MM-DD (JST).
- **Support**: open an issue or email contact@it-navi.com
