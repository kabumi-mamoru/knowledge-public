# AWS リソースの棚卸しと削除

最終確認: 2026-12

AWS アカウントを棚卸しして、使っていないリソースだけを削除した手順です(2026-12-22〜23 実施)。
コマンドは PowerShell で実行します。Claude Code での実施時は同じ内容を Git Bash で実行したため、ここでは PowerShell 用に書き直しています。

アカウント ID、ユーザー名、リソース名は `<アカウントID>` のような表記に置き換えています。

## 全体の流れ

1. 調べる(読み取りのみ)
2. 動いているシステムが使っているものを洗い出し、削除対象から外す
3. 削除する一覧を決めて、承認を得る
4. 控えを取る
5. 削除する
6. 動いているシステムに影響がないか確認する
7. [請求を確認する](billing.md)。必要なら [IAM ユーザーの設定を見直す](iam-review.md)

> **名前だけで判断しない。** 今回は、試作用に見える名前のロールと S3 バケットを、本番のシステムが使っていました。名前で消していたら、毎日の配信が止まるところでした。

---

## 1. 接続先を確認する

```powershell
aws --version
aws sts get-caller-identity
```

`aws` が見つからないときや、認証エラーになるときは、[AWS CLI のセットアップ](cli-setup.md)を見ます。

## 2. IAM を調べる

```powershell
# 全体の数。RootMFA が 1、RootKeys が 0 なら OK
aws iam get-account-summary --query "SummaryMap.{Users:Users,Roles:Roles,RootMFA:AccountMFAEnabled,RootKeys:AccountAccessKeysPresent}" --output table

# ユーザーごとの MFA・権限・アクセスキーの最終使用日
foreach ($u in (aws iam list-users --query "Users[].UserName" --output json | ConvertFrom-Json)) {
  Write-Host "== $u"
  aws iam get-user --user-name $u --query "User.[CreateDate,PasswordLastUsed]" --output text
  Write-Host "MFA:"
  aws iam list-mfa-devices --user-name $u --query "MFADevices[].EnableDate" --output text
  Write-Host "ポリシー:"
  aws iam list-attached-user-policies --user-name $u --query "AttachedPolicies[].PolicyName" --output text
  foreach ($k in (aws iam list-access-keys --user-name $u --query "AccessKeyMetadata[].AccessKeyId" --output json | ConvertFrom-Json)) {
    $last = aws iam get-access-key-last-used --access-key-id $k --query "AccessKeyLastUsed.[LastUsedDate,ServiceName,Region]" --output text
    Write-Host "キー ...$($k.Substring($k.Length - 4)) 最終使用: $last"
  }
}

# ロールの最終使用日(AWS が自動で作るロールは除く)
foreach ($r in (aws iam list-roles --query "Roles[?!starts_with(Path,'/aws-service-role/')].RoleName" --output json | ConvertFrom-Json)) {
  aws iam get-role --role-name $r --query "Role.[RoleName,CreateDate,RoleLastUsed.LastUsedDate]" --output text
}

# 自作ポリシー。2 列目(使用数)が 0 なら、どこにも付いていない
aws iam list-policies --scope Local --query "Policies[].[PolicyName,AttachmentCount]" --output text
```

## 3. リソースを全リージョンで調べる

リソースはリージョンごとに分かれているので、有効なリージョンをすべて調べます。順番に実行するため、数分かかります。

```powershell
$regions = aws ec2 describe-regions --query "Regions[].RegionName" --output json | ConvertFrom-Json
foreach ($r in $regions) {
  Write-Host "== $r"
  aws ec2 describe-instances --region $r --query "Reservations[].Instances[].[InstanceId,State.Name]" --output text
  aws ec2 describe-volumes --region $r --query "Volumes[].[VolumeId,Size,State]" --output text
  aws ec2 describe-addresses --region $r --query "Addresses[].[PublicIp,AssociationId]" --output text
  aws ec2 describe-nat-gateways --region $r --query "NatGateways[].[NatGatewayId,State]" --output text
  aws rds describe-db-instances --region $r --query "DBInstances[].DBInstanceIdentifier" --output text
  aws lambda list-functions --region $r --query "Functions[].[FunctionName,LastModified]" --output text
  aws ecr describe-repositories --region $r --query "repositories[].repositoryName" --output text
  aws cloudformation describe-stacks --region $r --query "Stacks[].[StackName,StackStatus]" --output text
  aws events list-rules --region $r --query "Rules[].[Name,State,ScheduleExpression]" --output text
  aws logs describe-log-groups --region $r --query "logGroups[].[logGroupName,storedBytes]" --output text
  aws ssm describe-parameters --region $r --query "Parameters[].Name" --output text
  aws ec2 describe-key-pairs --region $r --query "KeyPairs[].KeyName" --output text
  aws ec2 describe-security-groups --region $r --query "SecurityGroups[?GroupName!='default'].[GroupId,GroupName]" --output text
}

# リージョンに分かれていないもの
aws s3api list-buckets --query "Buckets[].[Name,CreationDate]" --output text
aws cloudfront list-distributions --query "DistributionList.Items[].[Id,DomainName]" --output text
aws route53 list-hosted-zones --query "HostedZones[].Name" --output text

# ECR Public は通常の ECR と別。us-east-1 を指定する
aws ecr-public describe-repositories --region us-east-1 --query "repositories[].repositoryName" --output text
```

- 特に費用がかかりやすいのは、EC2、EBS、Elastic IP、NAT ゲートウェイ、RDS です。今回はどれもありませんでした。
- 実施時は、このほかにスナップショット、AMI、ロードバランサー、DynamoDB、Secrets Manager、API Gateway、SNS、SQS、ECS も確認し、すべてなしでした。
- **この一覧に出ないからといって、課金がないとは限りません。** 調査の前に削除したリソースの分も、その月の請求には残ります。今回の課金の原因も、調査の 1 週間前に削除した EC2 でした。[請求の確認](billing.md)の手順でも確認します。
- Cost Explorer の API は 1 回 0.01 ドルかかるため、使っていません。請求額はコンソールの「請求とコスト管理」で確認します。

## 4. 動いているシステムが使っているものを洗い出す

### 4-1. 動いている Lambda を調べる

#### Lambda 関数を一覧する(リージョンごと)

Lambda はリージョンごとに分かれているので、使っていそうなリージョンをすべて確認します。
(Alexa スキルの関数は `us-west-2` などに作られることがあります)

```powershell
foreach ($r in "ap-northeast-1","ap-northeast-3","us-east-1","us-west-2") {
  Write-Host "== $r"
  aws lambda list-functions --region $r `
    --query "Functions[].[FunctionName,Runtime,PackageType,LastModified]" --output text
}
```

#### 関数ごとに「動いているか」を判断する

```powershell
$r = "ap-northeast-1"; $f = "<関数名>"
$start = (Get-Date).ToUniversalTime().AddDays(-30).ToString("yyyy-MM-ddTHH:mm:ssZ")
$end   = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")

# 直近 30 日の実行回数(None なら 0 回)
aws cloudwatch get-metric-statistics --region $r --namespace AWS/Lambda `
  --metric-name Invocations --dimensions Name=FunctionName,Value=$f `
  --start-time $start --end-time $end --period 2592000 --statistics Sum `
  --query "Datapoints[0].Sum" --output text

# コンテナイメージの出どころ(ECR)
aws lambda get-function --region $r --function-name $f --query "Code.ImageUri" --output text

# トリガー: EventBridge のスケジュール
$arn = aws lambda get-function --region $r --function-name $f --query Configuration.FunctionArn --output text
aws events list-rule-names-by-target --region $r --target-arn $arn

# トリガー: SQS などのイベントソース
aws lambda list-event-source-mappings --region $r --function-name $f

# 呼び出しを許可しているサービス(events / alexa-appkit など)
aws lambda get-policy --region $r --function-name $f --query Policy --output text
```

**判断の基準**

- 直近 30 日に実行されていて、トリガーがある → **動いている**
- 実行が 0 回で、トリガーもない → **使っていない**

#### リポジトリと Lambda を対応づける

- リポジトリの中のデプロイスクリプト(`deploy.ps1` など)に書かれた関数名や ECR リポジトリ名を確認します。
- リポジトリ名と関数名が同じでも、実際に使われているとは限りません。上の実行回数とトリガーで判断します。

GitHub のリポジトリ一覧の出し方とアーカイブの手順は、[Git と GitHub の使い方](../github/github-guide.md#8-使っていないリポジトリをアーカイブする)を見ます。

```powershell
gh api repos/<owner>/<repo>/contents --jq '.[].name'
gh api "repos/<owner>/<repo>/commits?per_page=1" --jq '.[0].commit.author.date'
```

### 4-2. 動いている Lambda が使っているものを調べる

```powershell
$r = "ap-northeast-1"; $f = "<本番の関数名>"

# 使っているロール・ロググループ・イメージ
aws lambda get-function --region $r --function-name $f --query "[Configuration.Role,Configuration.LoggingConfig.LogGroup,Code.ResolvedImageUri]" --output text

# 環境変数の名前だけを出す(値には秘密情報が入っていることがある)
aws lambda get-function-configuration --region $r --function-name $f --query "keys(Environment.Variables)" --output text

# 秘密情報ではない項目だけ、値も見る
aws lambda get-function-configuration --region $r --function-name $f --query "Environment.Variables.[<変数名1>,<変数名2>]" --output text

# ロールに付いているポリシー
aws iam list-attached-role-policies --role-name <本番のロール名> --query "AttachedPolicies[].PolicyName" --output text

# スケジュールの呼び出し先
aws events list-targets-by-rule --region $r --rule <本番のルール名> --query "Targets[].Arn" --output text

# スタックの中身
aws cloudformation list-stack-resources --region $r --stack-name <旧版のスタック名> --query "StackResourceSummaries[].[ResourceType,PhysicalResourceId]" --output text
```

スタックの一覧に出ていても、実物がすでに消えていることがあります。今回は、スケジュールのルールと SAM 用の S3 バケットがありませんでした。

### 4-3. 調査の結果(2026-12-22)

**残すもの**

| 対象 | 理由 |
|---|---|
| 本番の関数の Lambda / ECR、ルール、SSM のパラメーター、ロググループ | 毎日定時に稼働中 |
| 本番の関数が使うロールと、付属のポリシー 3 個 | **名前は試作用に見えるが、本番の関数が使用中** |
| 本番の関数が使う S3 バケット | **同上** |
| Alexa 用の Lambda とロール(us-west-2) | 使用中 |

**保留にしたもの**: 旧版のスタック、`aws-sam-cli-managed-default`、旧版のロール

使われていませんが、稼働中のシステムと同じ仕様の旧デプロイ版(SAM 版)と見られるため、残しました。

## 5. 削除の前に確認し、控えを取る

削除は元に戻せません。

```powershell
$b = "$env:USERPROFILE\aws-cleanup-backup-20261222"
New-Item -ItemType Directory -Force $b | Out-Null

# 日本語や特殊な文字を含むログで、文字コードのエラーが出るのを防ぐ
$env:PYTHONUTF8 = "1"; $env:PYTHONIOENCODING = "utf-8"
[Console]::OutputEncoding = [Text.Encoding]::UTF8

aws lambda get-function-configuration --region ap-northeast-1 --function-name <削除する関数名> | Out-File "$b\function-config.json" -Encoding utf8
aws logs filter-log-events --region ap-northeast-1 --log-group-name /aws/lambda/<削除する関数名> | Out-File "$b\function-log.json" -Encoding utf8
aws ec2 describe-security-groups --region us-east-1 --group-ids <SGのID> | Out-File "$b\sg-launch-wizard-1.json" -Encoding utf8

# セキュリティグループを使っているものがないこと(0 なら OK)
aws ec2 describe-network-interfaces --region us-east-1 --filters "Name=group-id,Values=<SGのID>" --query "length(NetworkInterfaces)"
```

- 控えにも秘密情報が入ることがあるので、**Git リポジトリの外**に置きます。
- ECR のイメージとキーペアは控えていません。イメージが必要になれば、アーカイブ済みのリポジトリから作り直します。

## 6. 削除する

```powershell
$r = "ap-northeast-1"

# Lambda → ECR → ログの順に消す
aws lambda delete-function --region $r --function-name <削除する関数名>
aws ecr delete-repository --region $r --repository-name <削除するリポジトリ名> --force   # --force は中のイメージごと消す
aws logs delete-log-group --region $r --log-group-name /aws/lambda/<削除する関数名>
aws logs delete-log-group --region $r --log-group-name /aws/lambda/lambda-ecr-demo

# ECR Public(空のリポジトリ)
aws ecr-public delete-repository --region us-east-1 --repository-name lambda-ecr-demo

# どこにも付いていないポリシー(3 個それぞれ)
aws iam delete-policy --policy-arn "arn:aws:iam::<アカウントID>:policy/service-role/<ポリシー名>"

# EC2 用の残り
aws ec2 delete-key-pair --region us-east-1 --key-name <キーペア名>
aws ec2 delete-key-pair --region ap-northeast-3 --key-name <キーペア名>
aws ec2 delete-security-group --region us-east-1 --group-id <SGのID>
```

結果: すべて成功しました。

## 7. 削除後に確認する

```powershell
$r = "ap-northeast-1"
aws lambda get-function --region $r --function-name <本番の関数名> --query "Configuration.[State,LastUpdateStatus]" --output text
# 期待する結果: Active  Successful
aws events describe-rule --region $r --name <本番のルール名> --query "[State,ScheduleExpression]" --output text
# 期待する結果: ENABLED  <スケジュール式>
aws iam list-attached-role-policies --role-name <本番のロール名> --query "length(AttachedPolicies)"
# 期待する結果: 3
```

**本番の関数を手動で実行しない。** 利用者全員に配信されます。次の定時配信が届くかで確認します。

---

## つまずいた点

| 症状 | 原因と対処 |
|---|---|
| `aws: command not found` | PATH に入っていない。[AWS CLI のセットアップ](cli-setup.md)のとおり追加する |
| Git Bash で `/aws/lambda/...` を渡すと `InvalidParameterException` | Git Bash が Windows のパスに変換してしまう。`export MSYS_NO_PATHCONV=1` を付けるか、PowerShell を使う |
| `'cp932' codec can't encode character` | ログの文字を cp932 で出力できない。手順 5 の `PYTHONUTF8` などを設定する。**控えが途中で切れるので、削除前に中身を確認する** |
