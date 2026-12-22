# Python の仮想環境(venv)とパッケージ管理

最終確認: 2026-12

venv は、プロジェクトごとに独立した Python 環境を作る標準機能です。プロジェクト間でパッケージの版がぶつかるのを防ぎます。

## 1. 基本の流れ

```powershell
cd my_project
python -m venv .venv                # 作る
.venv\Scripts\Activate.ps1          # 有効にする
python -m pip install requests      # パッケージを入れる
python -m pip freeze > requirements.txt
deactivate                          # 終わったら無効にする
```

有効にすると、行の先頭に `(.venv)` が付きます。

| 環境 | 有効にするコマンド |
|---|---|
| PowerShell | `.venv\Scripts\Activate.ps1` |
| コマンドプロンプト | `.venv\Scripts\activate.bat` |
| macOS / Linux | `source .venv/bin/activate` |

使われている Python の場所は、次で確認します。`.venv` の中のパスが出れば OK です。

```powershell
python -c "import sys; print(sys.executable)"
```

## 2. 既存プロジェクトの環境を再現する

```powershell
git clone https://github.com/<ユーザー名>/<リポジトリ名>.git
cd <リポジトリ名>
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## 3. パッケージを管理する

```powershell
python -m pip list                          # 一覧
python -m pip list --outdated               # 更新できるもの
python -m pip install "django==5.2.*"       # 版を指定する
python -m pip install --upgrade <パッケージ名>
```

- 開発だけで使うもの(pytest など)は、`requirements-dev.txt` に分けます。
- PowerShell 5.1 の `>` は UTF-16 で保存されます。pip は読めますが、ほかのツールで文字化けするときは `| Out-File requirements.txt -Encoding ascii` を使います。

## 4. .gitignore に追加する

`.venv` はコミットせず、`requirements.txt` から作り直します。

```gitignore
.venv/
```

## 5. Python の版を指定する

```powershell
py --list                       # Windows に入っている版
py -3.14 -m venv .venv
```

macOS / Linux では `python3.14 -m venv .venv` です。

## 6. 作り直す・消す

venv はフォルダを消すだけで削除できます。中身は `requirements.txt` から戻せますが、消す前にフォルダ名を確認します。

```powershell
deactivate
Remove-Item .venv -Recurse
```

## 7. オプション

| オプション | 意味 |
|---|---|
| `--system-site-packages` | 本体の Python に入っているパッケージも使えるようにする |
| `--without-pip` | pip を入れずに作る |
| `--upgrade-deps` | 作成時に pip を最新にする |

## 8. トラブルシューティング

**PowerShell で「スクリプトの実行が無効」と出る**

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**パッケージを入れるときにエラーになる**

```powershell
python -m pip install --upgrade pip
python -m pip cache purge
```

直らないときは、そのパッケージが使用中の Python の版に対応しているか確認します。
