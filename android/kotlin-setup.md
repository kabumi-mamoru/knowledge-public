# Kotlin / Android の開発環境

最終確認: 2026-12

Android Studio を主に使い、必要に応じて VS Code を併用する手順です。
Git と GitHub の設定は、[Git と GitHub の使い方](../github/github-guide.md)を見ます。

## 1. 必要なもの

| 項目 | 内容 |
|---|---|
| OS | 64 bit の Windows 10 / 11(macOS / Linux も可) |
| メモリ | 8 GB 以上(16 GB 以上を推奨) |
| CPU | 仮想化(VT-x / AMD-V)に対応し、BIOS で有効になっていること |
| JDK | 17 以上。Android Studio に同梱されているので、通常は別に入れなくてよい |

細かい条件は、[公式のインストール手順](https://developer.android.com/studio/install)で確認します。

### バージョンの組み合わせ

Android Gradle プラグイン(AGP)9.5 の場合です。新しい組み合わせは[公式の対応表](https://developer.android.com/build/releases/gradle-plugin)で確認します。

| 項目 | 値 |
|---|---|
| Gradle | 9.6.0 以上 |
| JDK | 17 以上 |
| SDK Build Tools | 36.0.0 以上 |
| 対応する API レベル | 37 まで |

## 2. Android Studio を入れる

1. [公式サイト](https://developer.android.com/studio)からダウンロードし、インストーラーを実行する
2. 初回のウィザードで「Standard」を選ぶ。SDK とエミュレーターもダウンロードされる
3. SDK を追加するときは、Settings → Languages & Frameworks → Android SDK を開く(見つからなければ、設定画面で「Android SDK」を検索する)

### エミュレーターを作る

1. Tools → Device Manager を開く
2. 仮想デバイスを追加し、機種とシステムイメージを選ぶ

Windows では、高速化に **Windows ハイパーバイザー プラットフォーム(WHPX)** を使います。「Windows の機能の有効化または無効化」でチェックを入れ、再起動します。

- HAXM は廃止され、今のエミュレーターでは使えません。
- Android Emulator hypervisor driver(AEHD)も、2026-12-31 で終了します。
- WHPX を使うので、**Hyper-V を無効にする必要はありません**。

確認:

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -accel-check
# 期待する結果: WHPX(...) is installed and usable.
```

### 最初のプロジェクトを作る

1. New Project →「Empty Activity」を選ぶ(Kotlin と Jetpack Compose の構成になる)
2. Name、Package name(例: `com.example.myapp`)、Minimum SDK を決める

## 3. 環境変数を設定する

ターミナルから `adb` や `emulator` を使うための設定です。

```powershell
$sdk = "$env:LOCALAPPDATA\Android\Sdk"
[Environment]::SetEnvironmentVariable("ANDROID_HOME", $sdk, "User")

$path = [Environment]::GetEnvironmentVariable("Path", "User")
$add = "$sdk\platform-tools;$sdk\emulator;$sdk\cmdline-tools\latest\bin"
[Environment]::SetEnvironmentVariable("Path", "$path;$add", "User")
```

1 回だけ実行し、ターミナルを開き直して確認します。

```powershell
adb version
emulator -list-avds
```

macOS / Linux では、`~/.zshrc` か `~/.bashrc` に書きます。

```bash
export ANDROID_HOME="$HOME/Library/Android/sdk"   # Linux は $HOME/Android/Sdk
export PATH="$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$ANDROID_HOME/cmdline-tools/latest/bin"
```

- `ANDROID_SDK_ROOT` は非推奨です。`ANDROID_HOME` を使います。
- `cmdline-tools` は、SDK Manager の SDK Tools タブで「Android SDK Command-line Tools (latest)」を入れると作られます。
- `sdkmanager` は非推奨になり、後継は [Android CLI](https://developer.android.com/tools/sdkmanager) の `android sdk` です。Android Studio を使うなら、SDK Manager の画面で足ります。

## 4. ビルドと実行

プロジェクトのフォルダで実行します。macOS / Linux では `./gradlew` です。

```powershell
.\gradlew assembleDebug      # ビルド
.\gradlew test               # テスト
.\gradlew lint               # 静的解析
.\gradlew installDebug       # 端末にインストール
.\gradlew clean              # ビルド結果を消す

emulator -avd <デバイス名>
adb shell am start -n com.example.myapp/.MainActivity
adb logcat --pid=$(adb shell pidof -s com.example.myapp)   # 起動中のアプリのログだけを見る
```

APK は `app/build/outputs/apk/debug/app-debug.apk` にできます。

## 5. VS Code を併用する場合

ブレークポイントでのデバッグ、画面のプレビュー、プロファイラーは、Android Studio を使います。VS Code は、軽い編集やターミナルからのビルドに向いています。

| 拡張機能 | 用途 |
|---|---|
| Kotlin(JetBrains 公式、`jetbrains.kotlin-server`) | 補完など。**Alpha 版で、Android プロジェクトの対応は試験的** |
| Error Lens | エラーを行内に表示する |

### .vscode/tasks.json

`Ctrl+Shift+B` でビルドできるようにします。

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build Debug APK",
            "type": "shell",
            "command": "./gradlew",
            "args": ["assembleDebug"],
            "group": { "kind": "build", "isDefault": true }
        },
        {
            "label": "Install Debug APK",
            "type": "shell",
            "command": "./gradlew",
            "args": ["installDebug"]
        },
        {
            "label": "Run Tests",
            "type": "shell",
            "command": "./gradlew",
            "args": ["test"]
        }
    ]
}
```

### .vscode/settings.json

```json
{
    "files.exclude": {
        "**/.gradle": true,
        "**/.idea": true,
        "**/build": true
    }
}
```

## 6. コードの書式をそろえる

`.editorconfig`:

```ini
[*.{kt,kts}]
indent_style = space
indent_size = 4
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
max_line_length = 120
```

`app/build.gradle.kts` に ktlint を追加します。最新版は [ktlint-gradle](https://github.com/JLLeitschuh/ktlint-gradle/releases) で確認します。

```kotlin
plugins {
    id("org.jlleitschuh.gradle.ktlint") version "15.0.1"
}

ktlint {
    android.set(true)
}
```

```powershell
.\gradlew ktlintCheck
.\gradlew ktlintFormat
```

## 7. .gitignore

```gitignore
# Android Studio / IntelliJ IDEA
*.iml
.gradle/
.idea/
.kotlin/
local.properties

# ビルド結果
build/
captures/
*.apk
*.aab

# 署名の鍵・秘密情報
*.jks
*.keystore
keystore.properties
google-services.json

# VS Code(共有する設定だけ残す)
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json

# OS
.DS_Store
Thumbs.db
```

`gradle/wrapper/gradle-wrapper.jar` は、CI でのビルドに必要なので**コミットします**。

## 8. GitHub Actions でビルドする

`.github/workflows/android.yml`:

```yaml
name: Android CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '17'
          cache: gradle

      - run: chmod +x gradlew
      - run: ./gradlew test lint assembleDebug

      - uses: actions/upload-artifact@v7
        with:
          name: app-debug
          path: app/build/outputs/apk/debug/app-debug.apk
```

### 秘密情報の扱い

- API キーは、手元では `local.properties`(Git 管理外)、CI では GitHub Secrets に置きます。
- 署名の鍵(`*.jks`、`*.keystore`)は、絶対にコミットしません。
- **アプリに埋め込んだキーは、APK から取り出せます。** パッケージ名と署名で利用を制限するか、サーバー側に置きます。

```yaml
      - name: local.properties を作る
        env:
          API_KEY: ${{ secrets.API_KEY }}
        run: echo "api.key=$API_KEY" >> local.properties
```

## 9. トラブルシューティング

| 症状 | 対処 |
|---|---|
| Gradle の同期に失敗する | JDK と Gradle の版を「バージョンの組み合わせ」と比べる。`.\gradlew --stop` と `.\gradlew clean` を試し、だめなら File → Invalidate Caches |
| エミュレーターが起動しない・遅い | BIOS の仮想化と WHPX が有効か、`emulator -accel-check` で確認する |
| 端末が認識されない | `adb kill-server` のあと `adb start-server`。USB デバッグの許可、ケーブル、ドライバーも確認する |
| VS Code で補完が効かない | `Developer: Reload Window` で読み込み直す。直らなければ Android Studio を使う |

### ビルドを速くする

`gradle.properties`:

```properties
org.gradle.jvmargs=-Xmx4g
org.gradle.parallel=true
org.gradle.caching=true
```

メモリが 8 GB の PC では、`-Xmx2g` にします。
