# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：従来：search_materials, MCP：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
　aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
- 気づき・疑問：ツール数の増加に伴い入力トークン数も増加した。しかし、質問内容や呼び出し回数が異なるため、ツール数のみが原因であるとは断定できない。同一の質問に対して利用可能なツール数を変化させた場合、回答精度やトークン消費量にどの程度の差が生じるのかが気になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：OpenAIのCodexを対象に、MCPサーバーの設定方法を公式ドキュメントで調査し、演習で使用した app/mcp_servers.json と比較した。
- 結果：演習ではJSON形式のapp/mcp_servers.jsonを使用するが、CodexではTOML形式のconfig.tomlを使用する。ユーザー全体に適用する場合は~/.codex/config.toml、特定の信頼済みプロジェクトに適用する場合は.codex/config.tomlに設定を記述する。コマンドによるMCPサーバーの起動には、演習と同様にcommandとargsを使用し、リモートサーバーへの接続にはurlを使用する。演習で使用したMCPサーバーをCodexの設定形式に置き換えると、以下のようになる。

  [mcp_servers.glossary]
  command = "uv"
  args = ["run", "python", "-m", "app.mcp_server"]

  [mcp_servers.fetch]
  command = "uvx"
  args = ["mcp-server-fetch==2026.11.11", "--no-readability-js"]

  [mcp_servers.aws]
  url = "https://knowledge-mcp.global.api.aws"

  また、CodexではCLIからMCPサーバーを登録することも可能である。

  codex mcp add glossary -- uv run python -m app.mcp_server
  codex mcp add aws --url https://knowledge-mcp.global.api.aws
  codex mcp list

  これらのコマンドをCodespaces上で実行したが、codex: command not foundと表示されたため、実際の接続の検証には至らなかった。さらに、Codexではenabled_toolsやdisabled_toolsによって利用可能なツールを制限できることも確認した。
- 気づき・疑問：演習とCodexでは設定ファイルの形式や適用範囲が異なる一方で、MCPサーバーへの接続に必要な情報は共通していた。MCPによって通信方法が標準化されることで、ツールの実装を特定のエージェントに依存させず、異なる開発環境やエージェント間で再利用できる点が重要だと考えた。また、Codexではサーバー単位だけでなくツール単位でも利用可否を設定できる。エージェントの目的に応じて利用可能なツールを制限することで、安全性の向上に加えて、コンテキスト消費量の削減やツール選択精度の改善にもつながるのではないかと考えた。

調査日：2026年11月29日

参照した公式ドキュメント：https://learn.chatgpt.com/docs/extend/mcp, https://learn.chatgpt.com/docs/config-file/config-reference
