# AWS の請求の確認と、課金が増えたときの対処

最終確認: 2026-12

請求額の確認、増えた原因の特定、通知の設定の手順です(2026-12-22〜23 実施)。コマンドは PowerShell で実行します。

## 1. 請求情報を IAM ユーザーで見られるようにする

`AdministratorAccess` が付いていても、初期設定では IAM ユーザーは請求情報を見られません。**ルートユーザーで 1 回だけ**有効にします。ポリシーの追加は不要です。

1. ルートユーザー(登録メールアドレス)でログインする
2. 右上のアカウント名 →「アカウント」を開く
3. 「IAM ユーザーおよびロールによる請求情報へのアクセス」の「編集」を押す
4. 「IAM アクセスをアクティブ化」にチェックを入れて「更新」を押す
5. ルートからサインアウトし、IAM ユーザーでログインし直す
6. 「請求とコスト管理」→「請求書」で、サービス別の内訳を見る

予算を作ってあれば、今月の実績はコマンドでも確認できます。

```powershell
$account = aws sts get-caller-identity --query Account --output text
aws budgets describe-budgets --account-id $account --query "Budgets[].[BudgetName,BudgetLimit.Amount,CalculatedSpend.ActualSpend.Amount]" --output text
# 表示の順: 予算名  上限(ドル)  今月の実績(ドル)
```

実績が上限を超えていたら、手順 3〜5 で原因を特定して止めます。

## 2. 課金が増えた原因(2026年12月の例)

| 項目 | 内容 |
|---|---|
| 課金の項目 | `BoxUsage:t2.micro`(EC2 の稼働時間。月約 9 ドル) |
| 原因 | バージニア(`us-east-1`)で、使っていない EC2 が動き続けていた。12 か月の無料枠が終わり、課金が始まったと推定 |
| 気づきにくかった理由 | CLI の既定リージョンが東京(`ap-northeast-1`)のため、普通に調べると `NotFound` になった |
| 稼働中のシステムとの関係 | なし(Lambda で動いている) |
| 解決方法 | EC2 を停止し、3 日後に削除(terminate)した |

調査の時点で、今月の実績は数ドルでした。削除しても、**それまでに使った分の請求は残ります**。

## 3. 原因を特定する

コンソールの Cost Explorer で、次のように絞り込みます(画面で見る分には無料)。

- 期間: 直近 3〜6 か月、粒度は月次
- サービス: EC2-Instances と EC2-Other
- グループ化: 「使用タイプ」、次に「リージョン」

使用タイプの先頭には、リージョンの略号が付きます。東京は `APN1-BoxUsage:...` です。**略号がない `BoxUsage:...` は us-east-1** を表します。

次に、全リージョンから動いている EC2 を探します。

```powershell
$regions = aws ec2 describe-regions --query "Regions[].RegionName" --output json | ConvertFrom-Json
foreach ($r in $regions) {
  $found = aws ec2 describe-instances --region $r --filters "Name=instance-state-name,Values=running,stopped" --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name,LaunchTime]" --output text
  if ($found) { Write-Host "$r : $found" }
}
```

## 4. EC2 を止めて削除する

先に、動いているシステムがその EC2 を使っていないことを確認します([調べ方](resource-cleanup.md#4-動いているシステムが使っているものを洗い出す))。

```powershell
$r = "us-east-1"; $i = "<インスタンスID>"

# 停止する。元に戻せる。stopped になれば EC2 の稼働時間の課金は止まる(ディスクの課金は続く)
aws ec2 stop-instances --region $r --instance-ids $i

# ディスク(EBS)が一緒に消えるかを確認する。true なら一緒に消え、false なら後で手動で消す
aws ec2 describe-instances --region $r --instance-ids $i --query "Reservations[].Instances[].BlockDeviceMappings[].[Ebs.VolumeId,Ebs.DeleteOnTermination]" --output text

# 数日止めて問題がなければ削除する。元に戻せない
aws ec2 terminate-instances --region $r --instance-ids $i
```

## 5. 残りがないか確認する

EC2 を消しても、次のものは残って課金が続くことがあります。何も表示されなければ OK です。

```powershell
$r = "us-east-1"
aws ec2 describe-volumes --region $r --query "Volumes[].[VolumeId,Size,State]" --output text
aws ec2 describe-addresses --region $r --query "Addresses[].[PublicIp,AllocationId]" --output text
aws ec2 describe-snapshots --region $r --owner-ids self --query "Snapshots[].[SnapshotId,VolumeSize]" --output text
aws ec2 describe-images --region $r --owners self --query "Images[].[ImageId,Name]" --output text
```

残っていたら、不要と確認してから個別に削除します。AMI は、先に登録を解除してからスナップショットを消します。

```powershell
aws ec2 delete-volume --region $r --volume-id <ボリュームID>
aws ec2 release-address --region $r --allocation-id <割り当てID>
aws ec2 deregister-image --region $r --image-id <AMIのID>
aws ec2 delete-snapshot --region $r --snapshot-id <スナップショットID>
```

いつ、だれが停止・削除したかは、90 日以内なら CloudTrail で確認できます。

```powershell
aws cloudtrail lookup-events --region us-east-1 --lookup-attributes "AttributeKey=EventName,AttributeValue=TerminateInstances" --query "Events[].[EventTime,EventName,Username]" --output text
```

今回は、ディスク・Elastic IP・スナップショット・AMI のどれも残っていませんでした。

## 6. 再発を防ぐ

- 試しに作った EC2 は、使い終わったら**停止ではなく削除**する。停止中もディスクの課金は続く
- 予算 `My Zero-Spend Budget` の通知メールを見逃さない(実績が 0.01 ドルと 5 ドルを超えたときに通知する設定。5 ドルの追加方法は手順 7)
- 急な増加に気づけるように、Cost Anomaly Detection も設定しておく
- 普段使わないリージョンも含めて、定期的に[全リージョンを調べる](resource-cleanup.md#3-リソースを全リージョンで調べる)

## 7. 5 ドルを超えたときの通知を追加する

既存の予算 `My Zero-Spend Budget` に、通知を 1 つ追加します。通知先は、既存の通知(0.01 ドル超)と同じメールアドレスにします。追加の費用はかかりません。

```powershell
$account = aws sts get-caller-identity --query Account --output text
$budget = "My Zero-Spend Budget"
$old = "NotificationType=ACTUAL,ComparisonOperator=GREATER_THAN,Threshold=0.01,ThresholdType=ABSOLUTE_VALUE"
$new = "NotificationType=ACTUAL,ComparisonOperator=GREATER_THAN,Threshold=5,ThresholdType=ABSOLUTE_VALUE"

# 既存の通知先を調べて、同じ宛先で追加する
$to = aws budgets describe-subscribers-for-notification --account-id $account --budget-name $budget --notification $old --query "Subscribers[].Address" --output json | ConvertFrom-Json
$subs = $to | ForEach-Object { "SubscriptionType=EMAIL,Address=$_" }
aws budgets create-notification --account-id $account --budget-name $budget --notification $new --subscribers $subs
```

確認:

```powershell
aws budgets describe-notifications-for-budget --account-id $account --budget-name $budget --query "Notifications[].[NotificationType,ComparisonOperator,Threshold,ThresholdType]" --output text
# 期待する結果: 0.01 と 5.0 の 2 行(どちらも ACTUAL  GREATER_THAN  ABSOLUTE_VALUE)
aws budgets describe-subscribers-for-notification --account-id $account --budget-name $budget --notification $new --query "length(Subscribers)"
# 期待する結果: 通知先の数
```

- `ACTUAL` は実績、`ABSOLUTE_VALUE` は金額(ドル)での判定です。`ThresholdType=PERCENTAGE` にすると、予算額に対する割合になるので注意します。
- 金額は月ごとに集計され、翌月は 0 から数え直します。
- 請求データの反映は遅れるため、**超えた瞬間には届きません**。また、通知するだけで、課金は止まりません。
- やめるときは、次のコマンドで消します。

```powershell
aws budgets delete-notification --account-id $account --budget-name $budget --notification $new
```
