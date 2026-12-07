# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E27CYZAGNYD0H0"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-07T13:43:34.970000+00:00 2026/12/07/[$LATEST]0fbb998a73df4a13b881d1959512bfca Using model: us.amazon.nova-lite-v1:0
2026-12-07T13:43:35.879000+00:00 2026/12/07/[$LATEST]0fbb998a73df4a13b881d1959512bfca Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンアシスタントというAIチャットボットです。いろいろな質問に答えたり、情報を提供したりするのが私の役割です。あなたが何か質問や話したいことがあったら、ぜひ教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 53, "totalTokens": 59, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T13:43:35.892000+00:00 2026/12/07/[$LATEST]0fbb998a73df4a13b881d1959512bfca REPORT RequestId: 3fced504-3fce-48a0-acc9-8089f682311e    Duration: 2758.84 ms    Billed Duration: 3114 ms        Memory Size: 128 MB       Max Memory Used: 90 MB  Init Duration: 354.35 ms

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：12月7日のログで、モデル `us.amazon.nova-lite-v1:0` の回答を確認した。入力6・出力53トークン、Lambdaの実行時間は約2.76秒だった。ログイン前のAPIアクセスは401になった。
  - 公開範囲：設定上、画面はURLを知っていれば開けるが、チャットAPIにはログインが必要。自由なサインアップは無効で、allowed_emailsに登録して作成したユーザーが利用する。
  - 構成：画面ファイルはS3に保存し、CloudFrontで配信する。Cognitoで認証し、API GatewayからLambdaを呼び、Bedrockで回答を生成する。ログはCloudWatch Logsに保存する。
  - 月額試算：
     - 利用者100人 × 1日10回 × 月20日 = 月20,000回と仮定した。
     - ログの実測値は、1回あたり入力6・出力53トークンだった。
     - Nova Liteの米国東部（バージニア北部）のStandard Tier料金は、100万トークンあたり入力$0.06、出力$0.24。
     - 月額推論費用 = 20,000 × (6 × 0.06 ÷ 1,000,000 + 53 × 0.24 ÷ 1,000,000) = $0.2616（約$0.26）。
     - 短いやり取り1回を基にした試算なので、質問や回答が長くなったり、会話履歴が増えたりすると費用も増える。
- AI ツールを使った箇所と、自分で確かめた範囲：AIにコードとログの整理を依頼した。デプロイと動作確認は自分で行った。
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  simplechat/lambda/index.pyのtemperatureを0.7から0.2に変更した。値を下げると、回答のばらつきが小さくなるか確かめるため。

- planの差分（最後の行と、変わるリソース）：
  Plan: 0 to add, 1 to change, 0 to destroy.
  aws_lambda_function.chatのsource_code_hashが変わり、update in-placeで更新された。

- 変更の前後の結果（同じ質問での違い）：
  「大阪の肥後橋駅の近くにオープンする小さなカフェの名前とコンセプトを5つ考えて、それぞれ理由を一言添えてください。」と、会話をクリアして各3回質問した。
  どちらの設定でも5案と理由が返った。0.2でも名前やテーマは毎回変わり、明確にばらつきが減ったとは感じなかった。「カフェ・ド・カルチャー」は2回登場したが、コンセプトは異なっていた。

- 戻し方と、戻した結果：
  temperatureを元の0.7に戻し、terraform plan・applyで再デプロイした。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-******-us-east-1 を削除しました。
