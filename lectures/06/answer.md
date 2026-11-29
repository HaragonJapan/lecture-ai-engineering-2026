# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：エージェントのツール：search_materials／mcp活用；glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：ツールは、数種類登録されているが、ツールの呼び出しは、最適なツールを呼び出している。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.py に、toolsの呼び出しを追加
- 結果：`uv run python -m app.mcp_agent --list-tools`を実行すると、モデルに見えてるツールが7個から8個に増加。また、説明文も追加されていた。
- 気づき・疑問：`mcp_servers.json`との関係性がよくわかっていない。本演習では、外部MCPサーバーを使用する際に、`mcp_servers.json`に記載するだけでよいのか？

