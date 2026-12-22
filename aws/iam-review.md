# IAM ユーザーの設定の見直し

最終確認: 2026-12

MFA、古いアクセスキー、重複した権限を見直す手順です。コマンドは PowerShell で実行します。
現状の調べ方は、[AWS リソースの棚卸しと削除](resource-cleanup.md#2-iam-を調べる)を見ます。

## 1. MFA を設定する

1. IAM ユーザーでログインし、右上のユーザー名 →「セキュリティ認証情報」→「MFA デバイスの割り当て」を開く
2. 「パスキー」か「認証アプリ」を選んで登録する(故障に備えて 2 台目もあると安心)

MFA を設定しても、**アクセスキーでの操作には MFA が求められません**。使わないキーは無効化します。

## 2. 古いアクセスキーを無効化する

無効化の前に、最後に使われた日時・サービス・リージョンと、そのときの作業を調べます。

```powershell
$user = "<ユーザー名>"; $suffix = "<末尾4文字>"   # キーの末尾 4 文字
$key = aws iam list-access-keys --user-name $user --query "AccessKeyMetadata[?ends_with(AccessKeyId,'$suffix')].AccessKeyId" --output text
aws iam get-access-key-last-used --access-key-id $key --query "AccessKeyLastUsed" --output text

# CloudTrail はリージョンごとに分かれている。上で表示されたリージョンを指定する(90 日以内の記録だけ)
$r = "<最後に使われたリージョン>"
aws cloudtrail lookup-events --region $r --lookup-attributes "AttributeKey=AccessKeyId,AttributeValue=$key" --max-items 5 --query "Events[].[EventTime,EventSource,EventName]" --output text
```

- そのキーを使っているツール(AWS CLI のプロファイル、ASK CLI、デプロイ用のスクリプトなど)がないかを確認します。
- Lambda などで動いているシステムは、通常はアクセスキーではなくロールで動きます。キーを無効化しても止まりません。

```powershell
# 無効化する($key は上で調べたもの)
aws iam update-access-key --user-name $user --access-key-id $key --status Inactive

# 元に戻す
aws iam update-access-key --user-name $user --access-key-id $key --status Active
```

無効化したキーを使う設定のツールは、次に使うときに認証で失敗します。別の認証情報に切り替えます(ASK CLI なら `ask configure`)。しばらく問題がなければ、キーを削除します。

```powershell
aws iam delete-access-key --user-name $user --access-key-id $key   # 元に戻せない
```

## 3. 重複したポリシーを外す

`AdministratorAccess`(全操作を許可)のような広いポリシーが付いていると、ほかの個別のポリシーは意味がありません。重複したものや、使っていないサービスのものは外します。

```powershell
aws iam list-attached-user-policies --user-name $user --query "AttachedPolicies[].[PolicyName,PolicyArn]" --output text
aws iam detach-user-policy --user-name $user --policy-arn <ポリシーの ARN>
```

普段の作業に管理者の権限は要らないことが多いので、必要な権限だけのポリシーにすることも検討します。

## 4. 確認する

```powershell
aws iam list-attached-user-policies --user-name $user --query "AttachedPolicies[].PolicyName" --output text
# 期待する結果: 必要なポリシーだけが表示される
aws iam list-mfa-devices --user-name $user --query "MFADevices[].EnableDate" --output text
# 期待する結果: 登録した日時が表示される
aws iam list-access-keys --user-name $user --query "AccessKeyMetadata[].Status" --output text
# 期待する結果: 使っているキーだけが Active
```
