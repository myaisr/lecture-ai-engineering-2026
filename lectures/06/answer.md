# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
            [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
            [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
            [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'What is Amazon S3?', 'context': '### S3 Versioning\n\nYou can use S3…
- 気づき・疑問：step4ではモデル応答回数が増えた。tool callが2回呼ばれ、翻訳や質問内容のリフレーズがされた？

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py`にツールを追加
- 結果：モデルに見えているツールが 8 個に増え、"第2回では何を学びますか？"という問いに対して以下の回答を得た。
第2回では、「**ファインチューニングとLoRA**」について学びます。

具体的な学習内容は以下の通りです：

1. **事前学習とファインチューニングの違い**
   - ファインチューニングが向く場面（出力形式、口調、特定タスクの振る舞いの制御）と、向かない場面（新しい事実のインプットなど、外部データ参照が向くケース）の理解。
2. **SFT（教師あり微調整）の基礎**
   - 入力と望ましい出力のペアによる学習の仕組みと、データの質・形式の重要性。
3. **PEFTとLoRAの考え方**
   - 全パラメータを更新せず、小さな低ランク行列（LoRA）だけを学習させることで、GPUメモリや保存容量を大幅に削減する仕組み。主なハイパーパラメータ（ランク $r$、学習率、エポック数）や過学習への注意点。
4. **QLoRAとの違い（発展）**
   - ベースモデルを4bitに量子化して読み込み、LoRAを適用する方法（QLoRA）の特徴と注意点。
5. **演習（Google Colab）**
   - 小さなモデル（Qwen3.5-0.8B）を架空のFAQデータでLoRA学習させ、学習前後での出力変化（JSON形式の遵守率や内容正解率など）を実際に体験する。

関連する回：第2回

- 気づき・疑問：機械学習やデータ分析のプロジェクトでmain.pyやpipeline.pyなどといったファイルを作るように、MCPを利用することで処理内容や搭載した機能の可読性を高められることを実感した。
