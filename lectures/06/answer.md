# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})`
- 気づき・疑問：MCPツールの名前は、設定上のサーバー名と公開されているツール名を組み合わせるため、サーバー名を変えるとモデルに見える名前も変わる。コマンド起動とURL接続は設定の形が違うが、エージェント側ではツールとして同じ形で扱われる点がわかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- 調べたソフトウェア：Visual Studio Code
- 調べた日付：2026年11月29日
- 参照した公式ドキュメント：https://code.visualstudio.com/docs/agent-customization/mcp-servers
- やったこと：VS CodeでMCPサーバーを設定する公式ドキュメントを確認し、ワークスペース用・ユーザー用の設定場所、コマンド起動、URL接続、有効範囲を本演習の`app/mcp_servers.json`と比較した。
- 結果：
  - 設定を書く場所：VS Codeではワークスペースの`.vscode/mcp.json`に書くか、コマンドパレットからユーザー設定としてMCPサーバーを登録する。演習ではリポジトリ内の`app/mcp_servers.json`にサーバー名をまとめている。
  - コマンドで起動する書き方：本演習の`"command": "uv"`に相当する設定を、VS Codeでは`"type": "stdio"`と`"command": "uv"`、必要な`"args"`で記述する。演習の例はサーバー名をキーにし、その中に`command`と`args`を書く形式。
  - URLで接続する書き方：本演習の`"url": "https://knowledge-mcp.global.api.aws"`に相当する設定を、VS Codeではリモートサーバーの設定として`"type": "http"`と`"url"`で記述する。VS Codeでは接続方式を明示する点が異なる。
  - 有効になる範囲：ワークスペースの`.vscode/mcp.json`は通常、そのワークスペース内で有効になる。コマンドパレットから登録するユーザー設定は、利用するVS Codeのプロファイルに対して有効になる。本演習の設定はリポジトリ内のファイル一つに固定されるため、プロジェクトだけで有効になる。
  - 形式の違い：本演習は`{"mcpServers":{"glossary":{"command":"uv","args":[...]}}}`という形式であるのに対し、VS Codeでは`{"servers":{"glossary":{"type":"stdio","command":"uv","args":[...]}}}`のように、サーバー一覧のキーと接続方式が明示される。リモートサーバーでは`"type": "http"`を加える。
- 気づき・疑問：設定形式は異なるものの、サーバー名、起動コマンド、引数、URLという本質的な接続情報は共通している。チームで共有する設定をリポジトリに置くか、自分個人の環境に置くかによって設定範囲を選べる点を確認できた。
