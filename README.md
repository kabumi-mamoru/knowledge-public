# Knowledge

開発環境やクラウドの手順をまとめたナレッジです。主に Windows と PowerShell での手順を書いています。

> **ご注意:** 内容は「最終確認」の時点で書いたもので、正確さや最新であることは保証しません。特に、削除や設定変更のコマンドは、影響を確認してから自己責任で実行してください。サービスの仕様や料金は変わるので、各公式ドキュメントでも確認してください。

## AWS

| 資料 | 内容 |
|---|---|
| [AWS CLI のセットアップ](aws/cli-setup.md) | 導入、認証、リージョンの設定 |
| [AWS CLI コマンド集](aws/cli-commands.md) | Lambda、ログ、定期実行、SSM、S3 などの確認・運用 |
| [コンテナを Lambda にデプロイする](aws/lambda-container-deploy.md) | Docker イメージを ECR に push して Lambda で動かす。Selenium と Chrome を使う場合 |
| [EC2 の作成と接続](aws/ec2-setup.md) | EC2 の作成、Tera Term と WinSCP での接続 |
| [リソースの棚卸しと削除](aws/resource-cleanup.md) | 使っていないものの調べ方、安全な消し方 |
| [請求の確認と、課金が増えたときの対処](aws/billing.md) | 請求の見方、原因の特定、通知の設定 |
| [IAM ユーザーの設定の見直し](aws/iam-review.md) | MFA、古いアクセスキー、権限 |

## GitHub

| 資料 | 内容 |
|---|---|
| [Git と GitHub の使い方](github/github-guide.md) | 初期設定、認証、連携、日常の操作、PR、アーカイブ |

## アプリ開発

| 資料 | 内容 |
|---|---|
| [Kotlin / Android の開発環境](android/kotlin-setup.md) | Android Studio、VS Code、GitHub Actions |
| [Expo プロジェクトの作成](react-native/expo-setup.md) | 作成から開発サーバーの起動まで |
| [Expo アプリを Android にインストールする](react-native/android-install.md) | 実機での確認、APK の作成 |

## Python

| 資料 | 内容 |
|---|---|
| [仮想環境(venv)とパッケージ管理](python/venv.md) | venv、requirements.txt |
| [必須ルール・ベストプラクティス](python/dev-rules.md) | コード品質、テスト、ログ、セキュリティ |

## 仮想環境

| 資料 | 内容 |
|---|---|
| [VirtualBox と Ubuntu Server](virtualization/virtualbox-ubuntu-server.md) | 仮想マシンの作成とインストール |

## 書き方のルール

- ジャンルのフォルダに置き、ファイル名は英小文字とハイフンにする
- 同じ手順は 1 か所だけに書き、ほかの資料からはリンクする
- 冒頭に「最終確認: 年-月」を書き、内容を見直したら更新する
- キー、パスワード、アカウント ID などは書かない。ユーザー名、リソース名、キーの末尾 4 文字のような、自分の環境を特定できる情報も `<ユーザー名>` のような表記に置き換える
- 他人の文章やコードは転載しない。参考にしたものは、リンクで示す
- 資料を追加・移動したら、この目次も更新する

## ライセンス

[CC0 1.0](LICENSE)(パブリックドメイン)で公開しています。出典の表示は不要で、商用を含めて自由に使えます。
