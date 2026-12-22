# Git と GitHub の使い方

最終確認: 2026-12

Git の初期設定から、GitHub との連携、日常の操作、プルリクエスト、リポジトリのアーカイブまでの手順です。
コマンドは PowerShell で実行します。

## 1. インストールを確認する

```powershell
git --version
gh --version
gh auth status      # 未ログインなら gh auth login を実行する
```

入っていないときは、winget でインストールし、ターミナルを開き直します。

```powershell
winget install -e --id Git.Git
winget install -e --id GitHub.cli
```

macOS は `brew install git gh`、Ubuntu は `sudo apt install git gh` です。

## 2. Git の初期設定

```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global core.editor "code --wait"      # VS Code を使う場合
git config --global init.defaultBranch main
git config --global core.autocrlf true             # Windows。macOS / Linux は input
```

## 3. GitHub の認証

HTTPS と SSH のどちらか一方を設定します。

### HTTPS(簡単)

```powershell
gh auth login
gh auth setup-git
```

`git push` ではアカウントのパスワードを使えません。`gh` を使わない場合は、Settings → Developer settings → Personal access tokens で、権限と期限を絞ったトークンを作ります。

### SSH

```powershell
# 鍵を作る。保存場所は既定のままでよい。パスフレーズを付けると安全
ssh-keygen -t ed25519 -C "your.email@example.com"

# 公開鍵(.pub)をコピーする。.pub が付かない秘密鍵は、だれにも渡さない
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | Set-Clipboard
```

GitHub の Settings → SSH and GPG keys → New SSH key に貼り付けて、接続を確認します。

```powershell
ssh -T git@github.com
# 期待する結果: Hi <ユーザー名>! You've successfully authenticated ...
```

## 4. 既存のフォルダを GitHub に連携する

1. **先に `.gitignore` を作る。** `.env`、鍵、ビルド結果などを、最初のコミットに入れないためです。
2. 最初のコミットを作る

   ```powershell
   cd <フォルダのパス>
   git init
   git add .
   git status      # 秘密情報や不要なファイルがないか確認する
   git commit -m "Initial commit"
   git branch -M main
   ```

3. GitHub にリポジトリを作って push する

   ```powershell
   gh repo create <リポジトリ名> --private --source . --remote origin --push
   ```

ブラウザで作る場合は、右上の「+」→「New repository」で、README を追加せずに作成し、次を実行します。

```powershell
git remote add origin https://github.com/<ユーザー名>/<リポジトリ名>.git
# SSH の場合: git@github.com:<ユーザー名>/<リポジトリ名>.git
git push -u origin main
```

`remote origin already exists` と出たら、登録済みです。`git remote -v` で確認し、違う場合は `git remote set-url origin <URL>` で直します。

### 既存のリポジトリを取得する

```powershell
gh repo clone <ユーザー名>/<リポジトリ名>
code <リポジトリ名>
```

## 5. 日常の操作

`main` には直接コミットせず、作業ごとにブランチを作ります。

```powershell
git switch main
git pull
git switch -c feature/new-feature      # 修正なら fix/...、文書なら docs/...

# ファイルを編集したら
git status
git diff                               # 表示を終えるには q を押す
git add <ファイル名>
git commit -m "feat: 新機能を追加"
git push -u origin feature/new-feature
```

変更したファイル名だけを見るには、`git diff --name-only`(ステージング前)を使います。

### コミットメッセージの書き方

```
<type>(<scope>): <subject>

<body>

<footer>
```

例:

```
feat(auth): Google ログインを追加

- OAuth 2.0 の認証を実装

Closes #42
```

| type | 用途 |
|---|---|
| feat | 新機能 |
| fix | バグ修正 |
| docs | ドキュメント |
| style | 動作に影響しない書式の変更 |
| refactor | リファクタリング |
| test | テスト |
| chore | ビルド・設定 |

## 6. プルリクエストと Issue

```powershell
gh pr create --base main
gh pr view --web
```

- コミットメッセージに `#123` と書くと、Issue に関連づきます。
- PR の本文に `Fixes #123` や `Closes #123` と書くと、既定ブランチへのマージ時に Issue が閉じます。

テンプレートは `.github/pull_request_template.md` に置きます。

```markdown
## 概要
変更内容の簡潔な説明

## 変更点
- [ ] 機能追加
- [ ] バグ修正
- [ ] リファクタリング

## テスト
- [ ] 自動テストを追加・更新した
- [ ] 手動で動作を確認した

## スクリーンショット(画面の変更がある場合)

## レビュアーへの注意事項
```

## 7. VS Code から使う

| 拡張機能 | 用途 |
|---|---|
| GitHub Pull Requests | PR と Issue の作成・レビュー |
| GitLens | 行ごとの変更履歴の表示 |
| Git Graph | ブランチの図示 |
| GitHub Actions | ワークフローの管理 |

- `Ctrl+Shift+G`: ソース管理を開く(ステージング、コミット)
- 左下のブランチ名: ブランチの作成・切り替え
- 左下の同期ボタン: pull と push

`settings.json` の例:

```json
{
    "git.autofetch": true,
    "git.enableSmartCommit": true,
    "github.gitProtocol": "https"
}
```

SSH を使う場合は、`github.gitProtocol` を `ssh` にします。

## 8. 使っていないリポジトリをアーカイブする

いきなり削除はせず、まずアーカイブします。読み取り専用になるだけで、あとから元に戻せます。

```powershell
gh repo list --limit 200 --json name,updatedAt,description `
  --jq '.[] | [.name, .updatedAt[:10], (.description//"")] | @tsv'

gh repo archive <owner>/<repo> --yes

# 確認(isArchived が true なら OK)
gh repo view <owner>/<repo> --json name,isArchived
```

元に戻すときは、`gh repo unarchive <owner>/<repo>` か、GitHub の Settings →「Unarchive this repository」を使います。

**削除は元に戻せません。** 削除するときは、事前に削除権限を追加します。

```powershell
gh auth refresh -s delete_repo
gh repo delete <owner>/<repo> --yes
```

リポジトリをアーカイブ・削除しても、AWS 側の Lambda、ECR、CloudFormation / SAM のスタック、EventBridge のルールは残ります。使っているかの調べ方と片付け方は、[AWS リソースの棚卸し](../aws/resource-cleanup.md)を見ます。

## 9. トラブルシューティング

### 認証エラー

```powershell
# HTTPS
gh auth status
gh auth login
gh auth setup-git

# SSH(ssh-agent のサービスが動いている場合)
ssh-add "$env:USERPROFILE\.ssh\id_ed25519"
```

### push が拒否される

リモートに、手元にない変更があります。取り込んでから push します。

```powershell
git pull --rebase origin <ブランチ名>
# コンフリクトしたら、直して git add してから
git rebase --continue
git push
```

### ブランチ名が違う(main / master)

```powershell
git branch --show-current
git branch -M main
```

### 大きなファイルでエラーになる

GitHub は 100 MB を超えるファイルを受け付けません。APK などのビルド結果は `.gitignore` に入れます。管理が必要な素材だけ、Git LFS を使います。

```powershell
git lfs install
git lfs track "*.psd"
git add .gitattributes
```
