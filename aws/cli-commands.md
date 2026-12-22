# AWS CLI コマンド集

最終確認: 2026-12

Lambda で動くシステムの確認と運用に使うコマンドです。PowerShell で実行します。
導入と認証は、[AWS CLI のセットアップ](cli-setup.md)を見ます。

`<...>` は実際の値に置き換えます。リージョンは既定値(`ap-northeast-1`)を使います。別のリージョンを見るときは `--region us-east-1` のように付けます。

> 本番の Lambda は、影響を確認せずに手動で実行しないでください。利用者への配信などが実際に動きます。

## 1. Lambda

```powershell
# 一覧(名前で絞り込み)
aws lambda list-functions --query "Functions[?contains(FunctionName, '<文字列>')].FunctionName" --output table

# 設定。環境変数の値には秘密情報が入っていることがあるので、必要な項目だけを出す
aws lambda get-function-configuration --function-name <関数名> --query "{Role:Role,Timeout:Timeout,Memory:MemorySize,Modified:LastModified}"

# 手動で実行する(実際に処理が動くので、影響を確認してから)
aws lambda invoke --function-name <関数名> response.json
Get-Content response.json

# 実行して、ログの末尾も見る(base64 で返るので変換する)
$log = aws lambda invoke --function-name <関数名> --log-type Tail response.json --query LogResult --output text
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($log))
```

`LastModified` は、最後に**更新**した日時です。最後に実行した日時は、ログか実行回数([調べ方](resource-cleanup.md#4-1-動いている-lambda-を調べる))で確認します。

## 2. ログ(CloudWatch Logs)

```powershell
# ロググループの一覧
aws logs describe-log-groups --log-group-name-prefix /aws/lambda/ --query "logGroups[].logGroupName" --output table

# 直近 1 時間のログ
aws logs tail /aws/lambda/<関数名> --since 1h

# 流れてくるログを見続ける(Ctrl+C で終わる)
aws logs tail /aws/lambda/<関数名> --follow
```

## 3. 定期実行(EventBridge)

```powershell
# ルールの一覧
aws events list-rules --query "Rules[].[Name,State,ScheduleExpression]" --output table

# 詳細と呼び出し先
aws events describe-rule --name <ルール名>
aws events list-targets-by-rule --rule <ルール名> --query "Targets[].Arn" --output text

# 一時停止と再開
aws events disable-rule --name <ルール名>
aws events enable-rule --name <ルール名>
```

`cron(...)` は UTC です。`cron(0 0 * * ? *)` は、日本時間の毎日 9:00 です。

## 4. 設定値・秘密情報(SSM Parameter Store)

```powershell
# 名前だけを一覧する
aws ssm get-parameters-by-path --path "/<アプリ名>/" --recursive --query "Parameters[].[Name,Type]" --output table

# 秘密ではない値を登録する・見る
aws ssm put-parameter --name "/<アプリ名>/<項目名>" --value "<値>" --type String
aws ssm get-parameter --name "/<アプリ名>/<項目名>" --query Parameter.Value --output text
```

- 秘密情報は `SecureString` で保存します。コマンドに直接書くと履歴に残るので、コンソールの「パラメータストア」で登録します。
- `--with-decryption` を付けると、秘密情報が画面に表示されます。必要なときだけ、1 件ずつ使います。

## 5. S3

```powershell
aws s3 ls
aws s3 mb s3://<バケット名> --region ap-northeast-1
aws s3 ls s3://<バケット名>/ --recursive --human-readable --summarize     # 中身と合計サイズ

# 公開を禁止する設定(新しいバケットでは初めから有効)
aws s3api put-public-access-block --bucket <バケット名> --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# 暗号化と、古いファイルを自動で消す設定の確認
aws s3api get-bucket-encryption --bucket <バケット名>
aws s3api get-bucket-lifecycle-configuration --bucket <バケット名>
aws s3api put-bucket-lifecycle-configuration --bucket <バケット名> --lifecycle-configuration file://lifecycle-config.json
```

## 6. IAM ロール

```powershell
aws iam create-role --role-name <ロール名> --assume-role-policy-document file://trust-policy.json
aws iam create-policy --policy-name <ポリシー名> --policy-document file://policy.json
aws iam attach-role-policy --role-name <ロール名> --policy-arn <ポリシーの ARN>

# 確認
aws iam get-role --role-name <ロール名> --query Role.Arn --output text
aws iam list-attached-role-policies --role-name <ロール名>
```

ログ出力だけなら、AWS 管理の `arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole` を付けます。ほかの権限は、必要なものだけに絞ります。

## 7. CloudFormation

```powershell
aws cloudformation describe-stacks --query "Stacks[].[StackName,StackStatus]" --output table
aws cloudformation describe-stack-resources --stack-name <スタック名>

# 作成に失敗した理由
aws cloudformation describe-stack-events --stack-name <スタック名> --query "StackEvents[?ResourceStatus=='CREATE_FAILED'].[LogicalResourceId,ResourceStatusReason]" --output table

# 削除(中のリソースも消える。元に戻せない)
aws cloudformation delete-stack --stack-name <スタック名>
```

## 8. 費用

請求額の確認は、[AWS の請求の確認](billing.md)を見ます。Cost Explorer の API(`aws ce ...`)は 1 回 0.01 ドルかかるので、コンソールの画面で見ます。
