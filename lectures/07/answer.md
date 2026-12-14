# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：pply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E15DLF85L2G9RQ
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T03:57:24.080000+00:00 2026/12/14/[$LATEST]e225ea67cfb44dd29a515c952a8111cf Using model: us.amazon.nova-lite-v1:0
2026-12-14T03:57:26.722000+00:00 2026/12/14/[$LATEST]e225ea67cfb44dd29a515c952a8111cf Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::801829805030:role/simplechat-shared-bedrock
2026-12-14T03:57:28.193000+00:00 2026/12/14/[$LATEST]e225ea67cfb44dd29a515c952a8111cf Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば、なんでも聞いてくださいね。楽しくお話しましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 31, "totalTokens": 33, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T03:57:28.202000+00:00 2026/12/14/[$LATEST]e225ea67cfb44dd29a515c952a8111cf REPORT RequestId: 9e39a78b-98e5-4376-bae7-72f0d126e933    Duration: 5764.61 ms    Billed Duration: 6036 ms        Memory Size: 128 MB    Max Memory Used: 92 MB   Init Duration: 270.97 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- ## 宿題

- どこまで進んだか：基礎
- やったこと：初回デプロイを完了し、公開URLでのログイン・チャット応答・未ログイン時のAPIアクセス拒否（401）を確認したうえで、ログ・公開範囲・AWS構成・月額試算を整理した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：
    - 確認時刻：2026-12-14T03:57:24Z〜03:57:28Z（UTC）
    - 使用モデル：`us.amazon.nova-lite-v1:0`（共有 Bedrock ロールへ自動切替して動作）
    - トークン数（`usage`）：入力 2 tokens / 出力 31 tokens / 合計 33 tokens
    - 実行時間・メモリ（`REPORT`）：Duration 5764.61 ms（Billed 6036 ms、初回 Init Duration 270.97 ms）、Memory Size 128 MB / Max Memory Used 92 MB
  - **公開範囲**：
    - 画面URL（CloudFront）：URLを知っていればログイン画面自体は誰でも表示できるが、ログインしないとチャット画面やAPIは使えない。
    - API（API Gateway `/chat`）：Cognito の認証トークンが必須であり、未ログイン（トークンなし・不正）のリクエストは 401 Unauthorized で拒否される。
    - サインアップ：画面に自己登録（Create Account）機能はなく、`allowed_emails` に登録して招待されたユーザーのみログインできる。
  - **構成**：
    - 配信・フロントエンド格納：`aws_cloudfront_distribution.website`（CDN配信）、`aws_s3_bucket.website`（Reactビルド資材格納・OAC経由アクセス）
    - 認証・認可：`aws_cognito_user_pool.main`、`aws_cognito_user_pool_client.main`、`aws_cognito_user.allowed`（招待制ユーザー管理とAPI Gatewayオーソライザー連携）
    - API受付・バックエンド実行：`aws_apigatewayv2_api.main`・`aws_apigatewayv2_authorizer.cognito`（認証付きHTTP API）、`aws_lambda_function.chat`・`aws_iam_role.lambda_exec`（Bedrock呼び出し処理）
    - 監視・状態管理：`aws_cloudwatch_log_group`（Lambda / API Gateway ログ）、S3バックエンド（Terraform state 管理）
  - **月額試算**（無料利用枠を引く前の金額・米国内 Standard 従量課金前提）：
    - 前提：利用者 100人 × 1日 10回 × 20日 = **月間 20,000回**、1回あたりの平均トークン数を **入力 2,000 tokens / 出力 500 tokens** と仮定（月間合計：入力 40M tokens、出力 10M tokens）。
    - モデル単価（Amazon Nova Lite / `us.amazon.nova-lite-v1:0`）：入力 **$0.06 / 100万トークン**、出力 **$0.24 / 100万トークン**[cite: 13]。
    - 推論の月額計算：`40 × $0.06 + 10 × $0.24 = $2.40 + $2.40 = $4.80 / 月`（約720円前後）[cite: 13]。
    - ※このほか Lambda（リクエスト数・GB秒）、API Gateway（HTTP API リクエスト数）、CloudFront / S3（データ転送量・リクエスト数）、CloudWatch Logs（ログ取込・保管量）の従量課金が別途かかる（各サービスの無料利用枠内であれば少額）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：Terraform コマンド実行手順の整理、および月額試算の計算式確認と記録文面の構成案作成。
  - 自分で確かめた範囲：`terraform plan` の作成リソース数（36件）・アカウントID・IAM権限、実ブラウザでの招待メールからの初回ログイン・パスワード変更・チャット応答、未ログイン状態での `curl` 応答（401）、CloudWatch Logs の実測トークン数・実行時間。
- 気づき・疑問：
  - クラウド公開時は「URLを知っていれば誰でもアクセスできる状態」にせず、Cognito による認証と `allowed_emails` によるユーザー制限を組み合わせることで、意図しない第三者の利用やLLM課金の暴走を防げることを実感した。
  - 会話履歴を保持するチャットでは往復を重ねるごとに過去履歴が入力トークンに積み上がるため、単価の低いモデル（Nova Lite など）を選ぶことが運用コスト管理に直結すると分かった[cite: 13, 18]。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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

- 片付けの状況：済 / 後で行う（予定の時期：2026年12月下旬　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
