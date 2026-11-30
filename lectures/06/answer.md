# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  - 用語集 MCP サーバー（`app/mcp_server.py`）に `server.tool()(tools.get_lecture_summary)` を 1 行追記し、`get_lecture_summary` ツールを追加公開した。
  - エージェント側（`app/mcp_agent.py`）は一切変更せず、`--list-tools` での公開ツール数の変化と、`--trace` 付きで講義内容に関する質問を実行した際のツール呼び出し挙動を検証した。
- 結果：
  - `--list-tools` の出力（モデルに見えているツール: 2 個）：
    - `[glossary_search_glossary]`
    - `[glossary_get_lecture_summary]`（追加公開により自動で認識）
  - `--trace` 実行結果（質問：`"第2回では何を学びますか？"`）：
    - `[tool call] glossary_get_lecture_summary({'lecture': 2})`
    - `[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA ...`
    - 取得した第2回の要約に基づき、事前学習とファインチューニングの違いや LoRA の仕組みについて正確な回答が生成された（入力 1,274 tokens / 出力 205 tokens / モデル応答 2 回）。
- 気づき・疑問：
  - MCP サーバー側でツールを追加公開するだけで、クライアント（エージェント）側のコードを一切変更しなくても起動時の接続でツールの名前・説明文・引数が自動共有され、LLM が適切に選択・呼び出しできることを確認できた。
  - ツール群を MCP サーバーとして分離することで、複数のエージェントから共通利用でき、機能追加や修正がサーバー側の 1 箇所で完結する設計のメリットを実感できた。
