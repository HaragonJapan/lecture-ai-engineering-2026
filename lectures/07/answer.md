# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-08b1caa4c9ea5e217200639140"
- STEP 4 の `cloudfront_distribution_id`："E2O4A3WFPZ7SPC"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T14:44:42.280000+00:00 2026/12/04/[$LATEST]b4f90dd9effa4eb38e6998c26ab4e57a Using model: us.amazon.nova-lite-v1:0
2026-12-04T14:44:43.635000+00:00 2026/12/04/[$LATEST]b4f90dd9effa4eb38e6998c26ab4e57a Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、具体的な日付が提供されていないため、今日が何の日であるかを特定することはできません。一般的に「今日は何の日」かを調べたい場合は、その日付で有名な記念日やイベント、誕生日などを調べる必要があります。\n\n例えば、以下の方法で調べることができます：\n\n1. **オンライン検索**: Googleなどの検索エンジンで「今日の日」と検索する。\n2. **カレンダーアプリ**: スマートフォンやコンピューターのカレンダーアプリで日付を確認する。\n3. **記念日サイト**: 特定の国の記念日や国際的な記念日を調べるためのウェブサイトを利用する。\n\n具体的な日付が分かれば、より詳細な情報を提供できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 157, "totalTokens": 163, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T14:44:43.640000+00:00 2026/12/04/[$LATEST]b4f90dd9effa4eb38e6998c26ab4e57a REPORT RequestId: adfc1f7a-5538-4262-b33d-0b044f35f89b    Duration: 3205.43 ms    Billed Duration: 3567 ms        Memory Size: 128 MB       Max Memory Used: 90 MB  Init Duration: 361.38 ms
```

- 気づき・疑問：Terraformを使用して、インフラを構築したことは、ありましたが、アプリまで公開可能だとは知りませんでした。
まだ、サンプルの中身は確認しておりませんが、何を行っているかを確認していきます。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：演習までを行いました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：演習部分に記載しております。
- AI ツールを使った箇所と、自分で確かめた範囲：実装内容に沿って行いました。(AIツールは、使用しておりません。)
- 気づき・疑問：Terraformでは、どの範囲までのCI/CDが可能なのか？

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：モデルを変更した。us.amazon.nova-lite-v1:0 から　us.amazon.nova-micro-v1:0 に
- plan の差分（最後の行と、変わるリソース）：
Plan: 0 to add, 1 to change, 0 to destroy.
Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
- 変更の前後の結果（同じ質問での違い）：
変更後は、以下の回答が返ってきた。
```
今日は何の日かを特定するには、具体的な日付が必要です。ただし、一般的によく知られた記念日やイベントは、特定の日付に固定されています。以下にいくつかの例を挙げてみます：
1. **2月14日** - バレンタインデー
2. **3月8日** - 国際女性デー
3. **4月22日** - 地球デー
4. **5月1日** - 国際労働者記念日（メーデー）
5. **6月21日** - 国際ヨガの日
6. **8月15日** - 敬老の日（日本）
7. **10月1日** - 国連の日（国際連合の日）
8. **12月25日** - クリスマス
もし今日の日付を教えてくだされば、その日の特筆すべき記念日やイベントについて具体的にお伝えすることもできます。
```
前回は、日付がわからないと回答できないとの内容でしたが、
今回は、日付がわからない代わりに、具体的な例を表示するようになった。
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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
