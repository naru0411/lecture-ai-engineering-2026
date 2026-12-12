# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EW0S5QJJTEBIG`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-12T06:47:49.625000+00:00 2026/12/12/[$LATEST]3ea31fb64e834f00bff9e96760cfc2d0 Using model: us.amazon.nova-lite-v1:0
2026-12-12T06:47:52.848000+00:00 2026/12/12/[$LATEST]3ea31fb64e834f00bff9e96760cfc2d0 Bedrock response: {"output": {"message": {"content": [{"text": "大規模言語モデル（Large Language Model, LLM）とは、人工知能（AI）の分野で使用される自然言語処理（NLP）モデルの一種です。これらのモデルは、膨大な量のテキストデータから学習され、自然言語を理解し生成する能力を持っています。以下に大規模言語モデルの特徴と応用例を説明します。\n\n### 特徴\n\n1. **大規模データセットによる学習**\n   - 膨大な量のテキストデータ（例：書籍、ウェブサイト、論文など）を使用して学習されます。\n   \n2. **多層ニューラルネットワーク**\n   - 多くの場合、Transformerアーキテクチャに基づいており、多層のニューラルネットワークを用いて文脈や意味を理解します。\n\n3. **膨大なパラメータ数**\n   - 数十億から数兆のパラメータを持つことが多く、これにより複雑な言語パターンを捉えることができます。\n\n4. **転移学習**\n   - 特定のタスクに特化させるために、元の学習データセットとは異なるデータセットで転移学習が行われることが多いです。\n\n5. **生成型モデル**\n   - 与えられた文脈やプロンプトに基づいて、新しい文章を生成することができます。\n\n### 応用例\n\n1. **チャットボット**\n   - カスタマーサポートや情報提供のためのインテリジェントなチャットボットを作成します。\n\n2. **翻訳**\n   - 異なる言語間の翻訳タスクで使用され、自然な文章を生成します。\n\n3. **テキスト生成**\n   - 記事、ストーリー、プログラミングコードなどのテキストを自動生成します。\n\n4. **要約**\n   - 長文のテキストから重要な情報を抽出し、要約を作成します。\n\n5. **文法修正**\n   - テキストの文法やスペルを修正し、読みやすさを向上させます。\n\n6. **質問応答システム**\n   - ユーザーの質問に対して適切な回答を提供します。\n\n### 代表的なモデル\n\n- **BERT（Bidirectional Encoder Representations from Transformers）**\n  - 文脈を理解し、"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 8, "outputTokens": 512, "totalTokens": 520, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T06:47:52.867000+00:00 2026/12/12/[$LATEST]3ea31fb64e834f00bff9e96760cfc2d0 REPORT RequestId: c4892e2f-4cf6-4a2a-9608-407f33ef0173    Duration: 5039.57 ms  Billed Duration: 5400 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 360.18 ms
```

- 気づき・疑問：Bedrock の応答が `max_tokens` に達して途中で途切れていた。出力トークン数の上限を調整すれば、回答を最後まで返せるのか気になった。また、アプリや認証、API、Lambda などの部品をそれぞれ作り、それらをつないで全体を組み立てていくイメージを持った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイ後、ログイン前の API 応答と、ログイン後のチャット処理の Lambda ログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-12 06:47 UTC に `us.amazon.nova-lite-v1:0` で実行。ログの usage は入力 8、出力 512、合計 520 トークン。Lambda の実行時間は約 5.04 秒、最大メモリ使用量は 90 MB。応答は `max_tokens` に達して途中で切れていた。
  - 公開範囲：CloudFront の画面は URL を知っていれば開けるが、チャットの利用には Cognito でのログインが必要。サインアップ・ログインできるのは `allowed_emails` に登録したアドレスのみ。未ログインで API を呼ぶと `HTTP/2 401` になる。
  - 構成：画面配信（CDN）は CloudFront、画面ファイルの保存は S3、利用者の認証は Cognito、API の入口は API Gateway、アプリの処理は Lambda、回答生成は Amazon Bedrock（Nova Lite）、ログは CloudWatch Logs が担当する。Terraform の state を保存する S3 バケットは、画面ファイル用の S3 バケットとは別。
  - 月額試算（推論のみ）：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回と仮定。1 回あたり入力 8・出力 512 トークンとして、入力は 20,000 × 8 ÷ 1,000 × $0.00006 = $0.0096、出力は 20,000 × 512 ÷ 1,000 × $0.00024 = $2.4576。合計は約 **$2.47/月**。2025年5月時点の米国東部（オハイオ）の単価を使った概算で、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs などの料金は含まない。実際の利用量や回答長によって変わる。plan の Lambda リージョンは `us-east-1`（バージニア北部）なので、実際の単価として使う場合は同リージョンの料金も確認する
- AI ツールを使った箇所と、自分で確かめた範囲：AI ツールは文章の修正と月額試算に使用した。plan・apply の結果、未ログイン時の API 応答、Lambda のログと usage・実行時間は自分で確認した。
- 気づき・疑問：今回のような安価なモデルを使う想定でも、今回の利用量では推論だけで月約 $2.47 かかることが分かった。ほかの AWS サービスの料金も加わるため、OpenAI や Anthropic など別のモデルを自社サービスで使う場合も、モデル単価や利用量、インフラ料金を含めて事前に試算しないと、想定よりコストがかさむ可能性があると感じた。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-・・・-us-east-1 を削除しました。`
