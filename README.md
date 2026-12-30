# SaaS・クラウドの障害情報の MCP サーバー（it-navi SaaS障害速報）

AI アシスタントから、AWS・Slack・GitHub などの SaaS・クラウドの障害情報を検索できる、読み取り専用のリモート MCP サーバーです。国内のサービスにも対応しています。会員登録（無料）だけで利用できます。

[English](#english)

このリポジトリには、接続の設定例と使い方を置いています。サーバーのソースコードは含みません。

## できること

- 「今、障害が起きているサービスはありますか」
- 「Slack につながりません。障害は発表されていますか」
- 「AWS の直近30日の障害を、影響の大きい順に一覧にしてください」
- 「GitHub の今週の障害を、社内への報告用にまとめてください」

## 始め方

1. [EOLチェッカーに会員登録](https://eolmanager.it-navi.com/login/)（無料）をして、ログインします。
2. [アカウントのページ](https://eolmanager.it-navi.com/account/#mcp)の「MCP サーバ」で、API キーを発行します。キーは、発行した直後の1回だけ表示します。
3. 利用する AI アシスタントに、接続先と API キーを設定します。

| 項目 | 値 |
|---|---|
| 接続先 | `https://mcp.it-navi.com/mcp` |
| 通信方式 | Streamable HTTP |
| 認証 | `Authorization: Bearer <API キー>` |
| 対応する MCP の仕様 | 2025-06-18・2025-03-26・2024-11-05 |

リクエストのヘッダー（Authorization）を設定できる MCP クライアントで利用できます。OAuth だけに対応するクライアントでは利用できません。

### Claude Code

```bash
claude mcp add --transport http it-navi-status https://mcp.it-navi.com/mcp --header "Authorization: Bearer <API キー>"
```

### 設定ファイル（.mcp.json）

[examples/mcp.json](examples/mcp.json) を、プロジェクトに `.mcp.json` という名前で置きます。API キーは環境変数 `IT_NAVI_API_KEY` から読み込むため、ファイルを共有してもキーは漏れません。

```json
{
  "mcpServers": {
    "it-navi-status": {
      "type": "http",
      "url": "https://mcp.it-navi.com/mcp",
      "headers": {
        "Authorization": "Bearer ${IT_NAVI_API_KEY}"
      }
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

すべてのツールは、データの読み取りだけを行います。

## 料金と回数

- 会員登録だけで、お試し用に1日5回まで無料で利用できます。
- [SaaS障害速報の Pro と Team](https://status.it-navi.com/plan/) では、回数の制限なく利用できます。EOLチェッカーの PRO と、契約が有効な組織に参加している会員も同じです。Starter の回数は無料と同じです。
- 回数は、2つの MCP サーバーの合計で数え、日本時間の0時に戻ります。ツールの呼び出しだけを数え、接続とツールの一覧の取得は数えません。

## データの取得元

各サービスの公式ステータスページを、5分ごとに確認しています。各社が発表する前の障害は含まれません。

値の取得と反映に、生成 AI は使っていません。

## 関連する MCP サーバー

- [it-navi-eol-mcp](https://github.com/it-navi-jp/it-navi-eol-mcp): 製品のサポート終了日（EOL）と CVE（`https://mcp.it-navi.com/eol`。PRO・組織）

API キーは共通です。両方を利用するときは、2つとも設定します。

## 関連するページ

- [障害情報の MCP サーバの使い方](https://status.it-navi.com/mcp/)（入力の項目と、影響の大きさの説明）
- [障害情報のダッシュボード](https://status.it-navi.com/board/)
- [利用規約](https://eolmanager.it-navi.com/terms/)・[プライバシーポリシー](https://eolmanager.it-navi.com/privacy/)

ご質問や不具合の報告は、このリポジトリの Issue か contact@it-navi.com までお寄せください。

## English

A read-only remote MCP server for SaaS and cloud incident status, including Japanese services. Free with an account. This repository contains setup examples only, not the server source code.

- **Endpoint**: `https://mcp.it-navi.com/mcp` (Streamable HTTP)
- **Authentication**: send `Authorization: Bearer <API key>`. Create a free account, then issue a key on the [account page](https://eolmanager.it-navi.com/account/#mcp). OAuth is not supported.
- **Tools**: `status_current`, `status_incidents` (up to 90 days), `status_list_services`
- **Price**: free trial quota of 5 calls per day with an account. No daily limit on SaaS障害速報 Pro and Team, EOLチェッカー PRO, or an organization contract
- **MCP protocol versions**: 2025-06-18, 2025-03-26, 2024-11-05
- **Language**: tool descriptions and most text values are in Japanese.
- **Support**: open an issue or email contact@it-navi.com
