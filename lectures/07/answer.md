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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1PQ3389HD60AE
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T14:45:13.481000+00:00 2026/12/06/[$LATEST]9cf7a4535bff40c6a70ab71a03b77dff Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:45:17.350000+00:00 2026/12/06/[$LATEST]9cf7a4535bff40c6a70ab71a03b77dff Bedrock response: {"output": {"message": {"content": [{"text": "強化学習と教師あり学習は、機械学習の二つの重要なアプローチです。以下に、それぞれの違いを簡潔に説明します。\n\n### 強化学習 (Reinforcement Learning)\n1. **学習方式**: 試行錯誤を通じて学習する。\n2. **フィードバック**: 環境からのフィードバック（報酬やペナルティ）に基づいて行動を調整する。\n3. **目的**: エージェントが環境内で最適な行動戦略を学び、長期的な報酬を最大化する。\n4. **データ**: 過去の経験（状態、行動、報酬、次の状態）に基づいて学習。\n5. **例**: ゲームでのエージェントの学習、ロボットのタスク遂行。\n\n### 教師あり学習 (Supervised Learning)\n1. **学習方式**: 既存のラベル付きデータセットを使って学習する。\n2. **フィードバック**: 教師（人間や既存のラベル）からの正解データに基づいて学習。\n3. **目的**: 与えられた入力データから正確な出力を予測する。\n4. **データ**: 入力データとそれに対応する正解ラベルのペアから学習。\n5. **例**: 画像認識、言語翻訳、株価予測。\n\n### 主な違い\n- **フィードバックの性質**: 強化学習は環境からのフィードバックに依存する一方、教師あり学習はラベル付けされたデータに依存する。\n- **目的**: 強化学習は長期的な報酬の最大化を目指すのに対し、教師あり学習は与えられたデータセットに基づく正確な予測を目指す。\n- **データの種類**: 強化学習は経験（状態、行動、報酬）に基づいて学習するが、教師あり学習は入力と正解のペアに基づいて学習する。\n\nこの二つのアプローチは異なる状況や課題に適しており、それぞれの長所を活かして使用されます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 22, "outputTokens": 483, "totalTokens": 505, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:45:17.361000+00:00 2026/12/06/[$LATEST]9cf7a4535bff40c6a70ab71a03b77dff REPORT RequestId: cad1bdb6-63b8-4a63-b8fd-adbbbb80fb87        Duration: 5742.10 ms    Billed Duration: 6138 ms        Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 395.18 ms
```

- 気づき・疑問：Terraformを用いることで、認証やAPI、推論などの異なる役割を担うサービスを一括して構築できた。また、実際に変更を適用する前にplanを通して変更対象と権限を確認できることが重要だと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：AWSへのデプロイと認証の確認、月額費用の試算、Nova Microへのモデル変更と復元、Gemini APIへの接続を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：動作：2026年12月6日23時45分頃（JST）にNova Liteで回答が生成されることを確認した。入力22トークン、出力483トークン、Lambdaの実行時間5742.10 ms、課金対象時間6138 ms、最大メモリ使用量90 MBであった。
公開範囲：CloudFrontの画面は公開されているが、チャットAPIの利用にはCognitoによる認証が必要である。登録済みの利用者のみログインでき、一般利用者のサインアップは許可されていない。未認証でのPOSTリクエストには401が返された。
構成：画面の配信はCloudFront、画面ファイルの保存はS3、利用者の認証はCognito、APIの受付はAPI Gateway、アプリの処理はLambda、回答の生成はBedrock、ログの管理はCloudWatch Logsが担う。また、Terraformのstateは別のS3バケットに保存される。
月額試算：利用者100人が1日10回、月20日利用するものと仮定すると、月間質問数は20,000回となる。Nova Liteの単価を100万入力トークンあたり0.06ドル、100万出力トークンあたり0.24ドルとして計算すると、入力費用は20,000 × 22 × 0.06 / 1,000,000 = 0.0264ドル、出力費用は20,000 × 483 × 0.24 / 1,000,000 = 2.3184ドルであり、合計2.3448ドル/月となる。これは無料枠を差し引く前の推論費用のみの試算であり、他のAWSサービスの料金や会話履歴による入力トークン数の増加は含まない。無料枠の適用可否は未確認である。
単価の参照先：https://aws.amazon.com/bedrock/pricing/ および https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock-with-aws-transform/
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを用いて実行手順の整理、PythonとTerraformの変更コードの作成、ログの分析、費用の試算、回答例の出力。AWS認証、コマンドの実行、ブラウザでの動作確認およびログの取得、回答の記載は自分で行った。
- 気づき・疑問：アプリケーション全体を再構築することなく、推論を担う部分のみを変更できることが興味深かった。利用するモデルの選定にあたっては、生成結果のみならず、実行時間や料金なども考慮する必要があると感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：terraform.tfvarsの`model_id`を`us.amazon.nova-lite-v1:0`から`us.amazon.nova-micro-v1:0`に変更し、同じ質問に対する回答内容と実行時間を比較した。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy. aws_lambda_function.chatの環境変数`MODEL_ID`のみが更新される計画であり、適用にも成功した。
- 変更の前後の結果（同じ質問での違い）：強化学習と教師あり学習の違いを簡潔に説明するよう質問した。Nova Liteは学習方式や目的などの観点から両者の違いを体系的に説明しており、Nova Microは具体例を通して説明していた。今回の測定ではNova Microの実行時間が約23.1%短くなった。ただし、各モデル1回の測定であるため、一般的な性能差を示すものではない。
- 戻し方と、戻した結果：terraform.tfvarsの`model_id`をNova Liteに戻して再適用した。発展1のplanで変更前のLambdaの`MODEL_ID`が`us.amazon.nova-lite-v1:0`であることを確認した。復元後の回答ログは未記録である。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini API、gemini-3.5-flash-lite。Codespacesからの直接呼び出しでは入力9トークン、出力47トークン、終了理由`STOP`を確認した。
- API の仕様（認証・リクエストとレスポンスの形）：x-goog-api-keyヘッダーで認証し、generateContentにPOSTリクエストを送信する。会話履歴は`contents`と`parts`を用い、assistantを`model`に変換した。回答は`candidates[0].content.parts`から取得し、トークン数は`usageMetadata`から取得した。urllib.requestを使用した。
- API キーの渡し方：AWS Secrets ManagerにAPIキーを保存し、Lambdaの実行ロールには当該シークレットのみを対象とする`secretsmanager:GetSecretValue`権限を付与した。Lambdaには環境変数を通してシークレットのARNを渡し、初回取得後はグローバル変数に保持するようにした。APIキーの値自体はTerraformのstateやソースコードに記載しない構成とした。
- 観測した失敗と、その原因・修正の根拠：最初のリクエストではGeminiのモデルIDがBedrockの`InvokeModel`に渡され、ValidationExceptionが発生した。デプロイ直後にコードと環境変数の更新が一時的に一致していなかった可能性がある。約20秒後、追加のコード修正を行わず再試行するとGemini APIへの接続に成功した。ただし、詳細な発生原因は確定できていない。
- 動作の結果（Lambda のログなど）：
  planは `Plan: 1 to add, 1 to change, 0 to destroy.` であり、IAMポリシーの追加とLambdaのコード・環境変数の更新が計画された。
  再デプロイ後、LambdaからGeminiへの接続に成功し、入力32トークン、出力269トークン、実行時間4014.92 ms、課金対象時間4366 ms、最大メモリ使用量92 MB、終了理由 `STOP` を確認した。

  ```text
  2026-12-06T14:58:43.160000+00:00 2026/12/06/[$LATEST]816a0a21918640d4a1e143f758af7a67 Using model: gemini-3.5-flash-lite
2026-12-06T14:58:43.467000+00:00 2026/12/06/[$LATEST]816a0a21918640d4a1e143f758af7a67 Error: An error occurred (ValidationException) when calling the InvokeModel operation: The provided model identifier is invalid.
2026-12-06T14:58:43.482000+00:00 2026/12/06/[$LATEST]816a0a21918640d4a1e143f758af7a67 REPORT RequestId: ca1abe8a-70ce-4c3c-9d71-8b30703e76e4        Duration: 2042.96 ms    Billed Duration: 2380 ms        Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 336.04 ms
2026-12-06T14:59:03.141000+00:00 2026/12/06/[$LATEST]1d5192dc8bcd423094fc5dfeb1256b21 Using model: gemini-3.5-flash-lite
2026-12-06T14:59:07.117000+00:00 2026/12/06/[$LATEST]1d5192dc8bcd423094fc5dfeb1256b21 Gemini usage: {"promptTokenCount": 32, "candidatesTokenCount": 269, "totalTokenCount": 301, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 32}], "serviceTier": "standard"}
2026-12-06T14:59:07.117000+00:00 2026/12/06/[$LATEST]1d5192dc8bcd423094fc5dfeb1256b21 Gemini finishReason: STOP
2026-12-06T14:59:07.155000+00:00 2026/12/06/[$LATEST]1d5192dc8bcd423094fc5dfeb1256b21 REPORT RequestId: ca65e89a-8bc2-4de8-8569-a47c377457dd        Duration: 4014.92 ms    Billed Duration: 4366 ms        Memory Size: 128 MB Max Memory Used: 92 MB  Init Duration: 350.08 ms
  ```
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
- `terraform destroy` の最後の行：Apply complete! Resources: 0 added, 0 changed, 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
