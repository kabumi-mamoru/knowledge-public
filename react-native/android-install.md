# Expo アプリを Android にインストールする

最終確認: 2026-12

プロジェクトの作り方は、[Expo プロジェクトの作成](expo-setup.md)を見ます。

## 1. 実機を準備する

1. 設定 → 端末情報 →「ビルド番号」を 7 回タップし、開発者向けオプションを有効にする
2. 設定 → 開発者向けオプション →「USB デバッグ」をオンにする(場所は機種によって違う)
3. USB ケーブルで PC につなぎ、「USB デバッグを許可しますか?」で「許可」を選ぶ

```powershell
adb devices      # 端末の番号の横に device と出れば OK
```

`adb` は Android SDK に入っています。設定は [Kotlin / Android の開発環境](../android/kotlin-setup.md)を見ます。

## 2. 開発中に確認する

### Expo Go を使う

1. Google Play から「Expo Go」をインストールする
2. 開発サーバーを起動する

   ```powershell
   cd my-app
   npx expo start
   ```

3. ターミナルで `a` を押すか、QR コードを Expo Go で読み取る

### 開発ビルドを使う

Expo Go に入っていないネイティブライブラリを使うときや、ストアに公開するアプリでは、開発ビルドを使います。PC に Android Studio が必要です。

```powershell
npx expo install expo-dev-client
npx expo run:android --device
```

2 回目からは `npx expo start` だけで確認できます。ネイティブライブラリの追加、`app.json` の変更、SDK の更新をしたときは、ビルドし直します。

## 3. APK を作ってインストールする(配布用)

Expo のクラウドでビルドします。Expo アカウントが必要です(無料で登録できます。無料枠の回数は expo.dev で確認します)。

1. EAS CLI を入れてログインする

   ```powershell
   npm install -g eas-cli
   eas login
   ```

2. 設定ファイルを作る

   ```powershell
   cd my-app
   eas build:configure
   ```

3. `eas.json` に `preview` プロファイルを追加する。指定しないと、ストア用の AAB になり、端末に直接入れられない

   ```json
   {
     "build": {
       "preview": {
         "android": {
           "buildType": "apk"
         }
       },
       "production": {}
     }
   }
   ```

4. ビルドする。混み具合によって時間がかかる

   ```powershell
   eas build -p android --profile preview
   ```

5. 終わると表示される URL から、APK を入れる
   - 端末で URL を開いてダウンロードし、タップする。「提供元不明のアプリ」の許可を求められたら、使ったブラウザだけに許可し、終わったら元に戻す
   - PC にダウンロードした場合は、`adb install <APK のパス>` で入れる
