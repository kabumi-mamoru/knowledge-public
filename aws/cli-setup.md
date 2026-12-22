# AWS CLI のセットアップ

最終確認: 2026-12

Windows に AWS CLI を入れて、認証情報を設定する手順です。コマンドは PowerShell で実行します。

## 1. AWS CLI がインストール済みか確認する

```powershell
aws --version
Get-Command aws -ErrorAction SilentlyContinue
```

- `aws-cli/2.x.x ...` と表示されれば、インストール済みです。
- 「認識されません」などのエラーが出れば、未インストールです。

## 2. AWS CLI をインストールする(winget)

```powershell
# 公式パッケージ(発行元が Amazon Web Services)であることを確認する
winget show -e --id Amazon.AWSCLI

# インストールする
winget install -e --id Amazon.AWSCLI
```

- インストールは、ユーザー単位のこともあります。その場合の場所は `%LOCALAPPDATA%\Programs\Amazon\AWSCLIV2\aws.exe` です。
- **ターミナルを開き直す**と、PATH の変更が反映されます。

確認:

```powershell
aws --version
# 期待する結果: aws-cli/2.x.x Python/3.x.x Windows/11 ...
```

インストール済みなのに `aws` が見つからないときは、PATH に追加します(今のターミナルだけに効きます)。

```powershell
$env:Path += ";$env:LOCALAPPDATA\Programs\Amazon\AWSCLIV2"
```

## 3. 認証情報を設定する

### 方法 A: ブラウザでログインする(`aws login`)

長期のアクセスキーを PC に保存しないので、方法 B より安全です。AWS CLI 2.32.0 以上が必要です。

```powershell
aws login --profile <プロファイル名>
aws sts get-caller-identity --profile <プロファイル名>
aws logout --profile <プロファイル名>      # 終わったら
```

- IAM ユーザーに `SignInLocalDevelopmentAccess` の権限が必要です(`AdministratorAccess` があれば不要)。
- 認証は最長 12 時間で切れます。切れたら、もう一度 `aws login` を実行します。
- この環境では、まだ動作を確認していません。
- IAM Identity Center を使っている場合は、`aws configure sso` を使います。

### 方法 B: アクセスキーを使う(`aws configure`)

アクセスキーは、コンソールで作ります。

1. IAM ユーザーでログインし、右上のユーザー名 →「セキュリティ認証情報」を開く(**ルートユーザーのキーは作らない**)
2. 「アクセスキーを作成」→「コマンドラインインターフェイス (CLI)」を選ぶ
3. 表示されたキーを `aws configure` に入力する。シークレットキーは、この画面でしか見られない
4. 古いキーは、動作を確認してから[無効化して削除する](iam-review.md#2-古いアクセスキーを無効化する)

```powershell
aws configure
```

| 項目 | 入力する内容 |
|---|---|
| AWS Access Key ID | IAM ユーザーのアクセスキー |
| AWS Secret Access Key | シークレットキー |
| Default region name | **リージョンのコード**(例: `ap-northeast-1`) |
| Default output format | `json`(空のまま Enter でも json になる) |

### Default output format とは

コマンドの結果を、どの形式で表示するかの既定値です。

| 形式 | 特徴 |
|---|---|
| `json` | 既定値。スクリプトでの処理や `--query` に向いている |
| `yaml` / `yaml-stream` | 人が読みやすい |
| `text` | タブ区切り。`Select-String` などで加工しやすい |
| `table` | 罫線つきの表。目で見て確認するのに向いている |

コマンドごとに `--output table` を付けて変えることもできます。

### 設定を確認する

```powershell
aws configure list              # キーは末尾 4 文字だけ表示される
aws sts get-caller-identity     # UserId / Account / Arn が表示されれば OK
```

### つまずいた点: リージョン欄に別の値を入れてしまった

`Default region name` にユーザー名を入れてしまうと、次のエラーで接続できません。

```
Could not connect to the endpoint URL: "https://sts.<間違った値>.amazonaws.com/"
```

直し方:

```powershell
aws configure set region ap-northeast-1   # 東京(大阪: ap-northeast-3)
aws sts get-caller-identity
```

### セキュリティの注意

- アクセスキーは `~\.aws\credentials` に保存されます。このファイルを **Git リポジトリに入れない**でください。
- IAM ユーザーの権限は、必要なものだけに絞ります。
- キーをコマンドの引数に直接書かないでください(`aws configure set aws_secret_access_key ...` など)。コマンドの履歴に残ります。
