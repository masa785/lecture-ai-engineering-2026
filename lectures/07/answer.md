# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：+ website_bucket_name        = (known after apply)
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-7244abb4f5e60c2bde21c0e4b2"
- STEP 4 の `cloudfront_distribution_id`："EXR1GSVD7WX1X"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T14:32:46.603000+00:00 2026/12/04/[$LATEST]b90a2187495c4db2ac43393e913adb72 Using model: us.amazon.nova-lite-v1:0
2026-12-04T14:32:47.339000+00:00 2026/12/04/[$LATEST]b90a2187495c4db2ac43393e913adb72 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to let me know. Whether it's about science, technology, history, or something else, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 52, "totalTokens": 53, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T14:32:47.341000+00:00 2026/12/04/[$LATEST]b90a2187495c4db2ac43393e913adb72 REPORT RequestId: a9d07ea7-567c-4a70-8f20-664ea0b0dd43    Duration: 2342.17 ms    Billed Duration: 2655 ms        Memory Size: 128 MB       Max Memory Used: 90 MB  Init Duration: 312.61 ms
```

- 気づき・疑問：複数のAWSのサービスを組み合わせることで、認証機能があるAIチャットbotを構築することができることがわかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：初回デプロイおよびコードを改変しての再デプロイ
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作：
          - 時刻：2026年12月4日 23:32
          - 使用モデル：us.amazon.nova-lite-v1:0
          - トークン数："inputTokens": 1, "outputTokens": 52, "totalTokens": 53, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0
          - 実行時間：2.34秒
     - 公開範囲：
          - チャット画面はCloudFront経由でアクセスできる
          - チャットを利用するには認証が必要である
          - ログアウトの状態でAPIにアクセスするとエラーとなり、HTTP 401が返ってくる
     - 構成：
          - CloudFront：Web画面を配信する
          - S3：Web画面のファイルを保存する
          - Cognito：ユーザー認証とログインを管理する
          - API Gateway：APIリクエストを受け付け、認証を行う
          - Lambda：Pythonでチャット処理を実行する
          - Amazon Bedrock：Nova Liteを利用してAIの回答を生成する
          - CloudWatch Logs：Lambdaの実行ログを記録する
          - IAM：AWSサービス間のアクセス権限を管理する
          - Terraform：AWSリソースをコードで構築・管理する
     - 月額試算：
          - 約 $3.516

- AI ツールを使った箇所と、自分で確かめた範囲：logの確認、リソースの確認
- 気づき・疑問：
     - terraformを使用するとまとめてAWSの各サービスを使用できる
     - AWSを使用することによって認証機能を楽に搭載できる

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
     - maxTokens、temperature
     - チャットbotの挙動がどう変化するのかを確かめるため
- plan の差分（最後の行と、変わるリソース）：
```text
Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-04T14:21:14.002+0000" -> (known after apply)
      ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "/EPfrQYvqKfFY+aEhqM/ozorARs/6A7zQHYdJfkcl+M="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```
- 変更の前後の結果（同じ質問での違い）：
     - 回答の量が増えた一方で、機械学習とは関係のない分野における回答を複数含めるようになった。
     - 量に関してはmaxTokensが影響しており、回答内容の正確性に関してはtemperatureが影響していると考えられる。
- 戻し方と、戻した結果：
     - terraform plan -out=day7.tfplan を実行後、terraform apply day7.tfplan を実行した。
     - 「Apply complete! Resources: 0 added, 1 changed, 0 destroyed.』が表示され、復元に成功した。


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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-""-us-east-1 を削除しました。
