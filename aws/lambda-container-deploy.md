# PowerShell環境でECRにDockerイメージをpushしてLambda関数で使用する手順書

最終確認: 2026-12

## 前提条件
- AWS CLI v2 設定済み([手順](cli-setup.md))
- Docker Desktop インストール済み(Docker 25.0 以上、buildx が使えること)
- PowerShell 5.1以上

## プロジェクト構成
```
lambda-ecr-demo/
├── Dockerfile
└── app.py
```

## 1. プロジェクトファイルを作成

### Dockerfile
```dockerfile
FROM public.ecr.aws/lambda/python:3.14

# 外部ライブラリをインストール
RUN pip install --no-cache-dir requests

# Lambda関数のコードをコピー
COPY app.py ${LAMBDA_TASK_ROOT}

# Lambda関数のハンドラーを指定
CMD [ "app.lambda_handler" ]
```

### app.py
```python
import json
import requests
from datetime import datetime

def lambda_handler(event, context):
    """
    ECRからデプロイされたLambda関数
    外部APIを呼び出してJSONを処理するサンプル
    """
    try:
        print(f"Event received: {json.dumps(event, default=str)}")
        
        # パラメータ取得
        if 'body' in event and event['body']:
            try:
                body = json.loads(event['body'])
                url = body.get('url', 'https://httpbin.org/json')
            except json.JSONDecodeError:
                url = 'https://httpbin.org/json'
        else:
            url = event.get('url', 'https://httpbin.org/json')
        
        # 外部APIを呼び出し
        print(f"Calling external API: {url}")
        response = requests.get(url, timeout=10)
        response.raise_for_status()
        
        api_data = response.json()
        
        # 結果を整形
        result = {
            'status': 'success',
            'timestamp': datetime.now().isoformat(),
            'container_info': {
                'function_name': context.function_name,
                'memory_limit': context.memory_limit_in_mb,
                'remaining_time_ms': context.get_remaining_time_in_millis()
            },
            'api_response': api_data,
            'message': f'Successfully called {url} from ECR-deployed Lambda!'
        }
        
        return {
            'statusCode': 200,
            'headers': {
                'Content-Type': 'application/json'
            },
            'body': json.dumps(result, ensure_ascii=False, indent=2)
        }
        
    except requests.RequestException as e:
        print(f"API call failed: {str(e)}")
        return {
            'statusCode': 500,
            'headers': {'Content-Type': 'application/json'},
            'body': json.dumps({
                'status': 'error',
                'message': f'API call failed: {str(e)}',
                'timestamp': datetime.now().isoformat()
            })
        }
    
    except Exception as e:
        print(f"Unexpected error: {str(e)}")
        return {
            'statusCode': 500,
            'headers': {'Content-Type': 'application/json'},
            'body': json.dumps({
                'status': 'error',
                'message': f'Internal error: {str(e)}',
                'timestamp': datetime.now().isoformat()
            })
        }
```

> このサンプルは、受け取った URL にそのままアクセスします。外部に公開する場合は、呼び出せる URL を許可リストで制限してください。

## 2. ECRリポジトリを作成

```powershell
# ECRリポジトリを作成
aws ecr create-repository --repository-name lambda-ecr-demo --region ap-northeast-1 --image-scanning-configuration scanOnPush=true

# 出力例:
# "repositoryUri": "123456789012.dkr.ecr.ap-northeast-1.amazonaws.com/lambda-ecr-demo"
```

## 3. Dockerイメージをビルド・push

### プロジェクトディレクトリに移動
```powershell
mkdir lambda-ecr-demo
cd lambda-ecr-demo
# 上記のDockerfileとapp.pyを配置
```

### ECRにログイン
```powershell
aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin [YOUR_ACCOUNT_ID].dkr.ecr.ap-northeast-1.amazonaws.com
```

### 単一アーキテクチャでビルド・push（重要）
```powershell
# Lambda が受け付ける形式でビルドする(--provenance=false が必要)
docker buildx build --platform linux/amd64 --provenance=false -t lambda-ecr-demo .

# イメージにタグを付ける
docker tag lambda-ecr-demo:latest [YOUR_ACCOUNT_ID].dkr.ecr.ap-northeast-1.amazonaws.com/lambda-ecr-demo:latest

# ECRにpush
docker push [YOUR_ACCOUNT_ID].dkr.ecr.ap-northeast-1.amazonaws.com/lambda-ecr-demo:latest
```

### イメージ確認
```powershell
aws ecr describe-images --repository-name lambda-ecr-demo --region ap-northeast-1
```

## 4. Lambda関数を作成

### IAMロール確認（必要に応じて作成）
```powershell
# 既存のLambda実行ロールを確認
aws iam list-roles --query "Roles[?AssumeRolePolicyDocument.Statement[?Principal.Service=='lambda.amazonaws.com']].{RoleName:RoleName,Arn:Arn}" --output table
```

### Lambda関数作成
```powershell
aws lambda create-function --function-name lambda-ecr-demo --package-type Image --code ImageUri=[YOUR_ACCOUNT_ID].dkr.ecr.ap-northeast-1.amazonaws.com/lambda-ecr-demo:latest --role arn:aws:iam::[YOUR_ACCOUNT_ID]:role/service-role/[YOUR_LAMBDA_ROLE] --timeout 30 --memory-size 256 --region ap-northeast-1
```

## 5. Lambda関数をテスト

### 基本テスト
```powershell
# 空のJSONでテスト
aws lambda invoke --function-name lambda-ecr-demo --cli-binary-format raw-in-base64-out --payload "{}" output.json --region ap-northeast-1

# 結果確認
$response = Get-Content output.json | ConvertFrom-Json
$response.body | ConvertFrom-Json | ConvertTo-Json -Depth 3
```

### URLパラメータ付きテスト
```powershell
# テストペイロードファイルを作成
# BOM なしの UTF-8 で保存する(.NET の既定)。フルパスで指定しないと、別のフォルダに保存されることがある
[System.IO.File]::WriteAllText("$PWD\payload.json", '{"url": "https://api.github.com/users/octocat"}')

# Lambda関数を実行
aws lambda invoke --function-name lambda-ecr-demo --cli-binary-format raw-in-base64-out --payload file://payload.json output2.json --region ap-northeast-1

# 結果確認
$response = Get-Content output2.json | ConvertFrom-Json
$response.body | ConvertFrom-Json | ConvertTo-Json -Depth 3
```

## 6. イメージの更新

```powershell
# コードを修正後、新しいイメージをビルド・push
docker buildx build --platform linux/amd64 --provenance=false -t lambda-ecr-demo .
docker tag lambda-ecr-demo:latest [YOUR_ACCOUNT_ID].dkr.ecr.ap-northeast-1.amazonaws.com/lambda-ecr-demo:latest
docker push [YOUR_ACCOUNT_ID].dkr.ecr.ap-northeast-1.amazonaws.com/lambda-ecr-demo:latest

# Lambda関数のイメージを更新
aws lambda update-function-code --function-name lambda-ecr-demo --image-uri [YOUR_ACCOUNT_ID].dkr.ecr.ap-northeast-1.amazonaws.com/lambda-ecr-demo:latest --region ap-northeast-1
```

## 7. クリーンアップ

削除は元に戻せません。ほかで使っていないかを、[棚卸しの手順](resource-cleanup.md#4-動いているシステムが使っているものを洗い出す)で先に確認します。

```powershell
# Lambda関数を削除
aws lambda delete-function --function-name lambda-ecr-demo --region ap-northeast-1

# ECRリポジトリを削除
aws ecr delete-repository --repository-name lambda-ecr-demo --force --region ap-northeast-1
```

## 重要なポイント

1. **ビルドのオプション**: `--platform linux/amd64 --provenance=false` を付ける。付けないと、Lambda が対応していない形式になることがある。以前の `DOCKER_BUILDKIT=0` は使わない
2. **ファイルエンコーディング**: PowerShellでJSONファイルを作成する際は、BOM が付かない `[System.IO.File]::WriteAllText()` を使用
3. **アカウントID**: コマンド内の `[YOUR_ACCOUNT_ID]` を実際のAWSアカウントIDに置き換え
4. **リージョン**: 必要に応じて `ap-northeast-1` を適切なリージョンに変更
5. **IAMロール**: Lambda実行に必要な権限を持つロールを指定
6. **`--cli-binary-format raw-in-base64-out`**: AWS CLI v2 で JSON をそのまま渡すために必要
7. **イメージの更新**: `latest` に push しただけでは反映されない。`update-function-code` を必ず実行する

## Selenium と Chrome を使う場合

Dockerfile は、[umihico/docker-selenium-lambda](https://github.com/umihico/docker-selenium-lambda)(MIT ライセンス)の `Dockerfile` を元にします。Chrome が動くのに必要なライブラリの一覧と、Chrome・ChromeDriver の入れ方は、原本を見ます。

原本から変えるとよい点です(変更後のビルドは未確認なので、使う前に動作を確認します)。

| 項目 | 変える内容 |
|---|---|
| 日本語の表示 | 画面のキャプチャで文字化けしないように、`google-noto-sans-cjk-ttc-fonts` と `google-noto-serif-cjk-ttc-fonts` を `dnf install` に加える |
| Chrome の版 | 版を `ARG` にまとめ、Chrome と ChromeDriver で必ず同じ版を使う。最新の安定版は [Chrome for Testing](https://googlechromelabs.github.io/chrome-for-testing/) で確認する |
| ダウンロードの失敗 | `curl` に `-f` を付け、失敗したらビルドを止める |
| Python のパッケージ | `boto3`、`Pillow`、`requests` など、使うものを `pip install --no-cache-dir` で加える |
| ベースイメージ | 原本は digest で固定している。固定すると同じ結果でビルドできる。版を上げるときは、新しい digest に変える |

ビルドには、このページと同じオプションを付けます。

```powershell
docker buildx build --platform linux/amd64 --provenance=false -t <イメージ名> .
```
