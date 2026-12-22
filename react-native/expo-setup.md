# React Native(Expo)プロジェクトの作成

最終確認: 2026-12

プロジェクトを作り、GitHub に連携して、開発サーバーを起動するまでの手順です。
プロジェクト名は `my-app` を例にしています。

## 1. 準備

Node.js の LTS 版が必要です。

```powershell
node --version
npm --version
```

## 2. プロジェクトを作る

```powershell
npx create-expo-app@latest my-app
cd my-app
```

最小構成などで始めるときは、`--template` を付けます。

```powershell
npx create-expo-app@latest my-app --template blank-typescript
```

| テンプレート | 内容 |
|---|---|
| `default` | 複数画面のアプリ向け。Expo Router と TypeScript 入り(指定しない場合はこれ) |
| `blank` | 最小構成 |
| `blank-typescript` | 最小構成 + TypeScript |
| `tabs` | タブ画面つき。Expo Router と TypeScript 入り |

## 3. GitHub に連携する

`.gitignore` は、プロジェクトの作成時に自動で作られます。
手順は [既存のフォルダを GitHub に連携する](../github/github-guide.md#4-既存のフォルダを-github-に連携する) を見ます。

## 4. 開発サーバーを起動する

```powershell
npx expo start
```

スマホに Expo Go を入れて、表示された QR コードを読み込むと、画面を確認できます(iOS は App Store、Android は Google Play)。

## 5. Expo Go と開発ビルドの使い分け

| 方法 | 向いている場面 |
|---|---|
| Expo Go | 作り始めや学習。使えるネイティブライブラリは、Expo Go に入っているものだけ |
| 開発ビルド | ストアに公開するアプリ。任意のネイティブライブラリを使える |

Android の実機での確認、開発ビルド、APK の作成は、[Android へのインストール](android-install.md)を見ます。
iOS で配布するには、Apple Developer Program への登録(有料)が必要です。
