# メモアプリ (Note App)

Expoを使用して開発されたシンプルで使いやすいメモアプリです。

## 📱 機能

- 📝 メモの作成・編集・削除
- 📁 メモのカテゴリ分け
- 🔍 メモの検索機能
- 🌙 ダークモード対応
- 📱 レスポンシブデザイン
- 💾 ローカルストレージでのデータ保存

## 🛠️ 技術スタック

- **フレームワーク**: Expo (React Native)
- **言語**: TypeScript
- **状態管理**: React Context API / Redux Toolkit
- **データベース**: AsyncStorage / SQLite
- **UIライブラリ**: React Native Elements / NativeBase
- **アイコン**: Expo Vector Icons

## 📋 前提条件

以下のソフトウェアがインストールされている必要があります：

- Node.js (v16以上)
- npm または yarn
- Expo CLI
- Android Studio (Android開発用)
- Xcode (iOS開発用、macOSのみ)

## 🚀 セットアップ

### 1. プロジェクトの初期化

```bash
# Expo CLIのインストール
npm install -g @expo/cli

# プロジェクトの作成
npx create-expo-app@latest noteApp --template blank-typescript

# プロジェクトディレクトリに移動
cd noteApp
```

### 2. 必要な依存関係のインストール

```bash
# 基本的な依存関係
npm install @react-navigation/native @react-navigation/stack
npm install react-native-screens react-native-safe-area-context
npm install @react-native-async-storage/async-storage
npm install expo-vector-icons

# UIライブラリ（選択肢）
npm install react-native-elements
# または
npm install native-base react-native-svg react-native-safe-area-context
```

### 3. 開発サーバーの起動

```bash
# 開発サーバーを起動
npx expo start

# または
npm start
```

### 4. アプリの実行

- **iOS**: iOS Simulatorで実行するか、Expo GoアプリでQRコードをスキャン
- **Android**: Android Emulatorで実行するか、Expo GoアプリでQRコードをスキャン
- **Web**: ブラウザで `http://localhost:8081` にアクセス

## 📁 プロジェクト構造

```
noteApp/
├── src/
│   ├── components/          # 再利用可能なコンポーネント
│   │   ├── NoteCard.tsx
│   │   ├── NoteForm.tsx
│   │   └── SearchBar.tsx
│   ├── screens/            # 画面コンポーネント
│   │   ├── HomeScreen.tsx
│   │   ├── NoteDetailScreen.tsx
│   │   └── AddNoteScreen.tsx
│   ├── navigation/         # ナビゲーション設定
│   │   └── AppNavigator.tsx
│   ├── services/           # データ処理サービス
│   │   └── NoteService.ts
│   ├── types/              # TypeScript型定義
│   │   └── index.ts
│   └── utils/              # ユーティリティ関数
│       └── helpers.ts
├── assets/                 # 画像、フォント等の静的ファイル
├── App.tsx                 # メインアプリコンポーネント
├── app.json               # Expo設定ファイル
├── package.json           # 依存関係
└── tsconfig.json          # TypeScript設定
```

## 🎨 主要な機能の実装

### メモのデータ構造

```typescript
interface Note {
  id: string;
  title: string;
  content: string;
  category?: string;
  createdAt: Date;
  updatedAt: Date;
  isFavorite: boolean;
}
```

### 主要な画面

1. **ホーム画面**: メモ一覧の表示
2. **メモ詳細画面**: メモの詳細表示・編集
3. **メモ追加画面**: 新しいメモの作成
4. **設定画面**: アプリ設定

## 🔧 開発コマンド

```bash
# 開発サーバー起動
npm start

# iOSシミュレーターで実行
npm run ios

# Androidエミュレーターで実行
npm run android

# Webブラウザで実行
npm run web

# ビルド
npx expo build:android
npx expo build:ios

# 公開
npx expo publish
```

## 📱 アプリの特徴

- **直感的なUI**: シンプルで使いやすいインターフェース
- **高速な検索**: タイトルと内容での全文検索
- **カテゴリ管理**: メモの整理と分類
- **オフライン対応**: ローカルストレージでのデータ保存
- **レスポンシブ**: 様々な画面サイズに対応

## 🚀 デプロイ

### Expo Application Services (EAS)

```bash
# EAS CLIのインストール
npm install -g @expo/eas-cli

# ログイン
eas login

# ビルド設定
eas build:configure

# ビルド実行
eas build --platform all
```

### ストア公開

- **App Store**: iOSアプリの公開
- **Google Play Store**: Androidアプリの公開

## 🤝 コントリビューション

1. このリポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add some amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを作成

## 📄 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 📞 サポート

問題や質問がある場合は、GitHubのIssuesページで報告してください。

---

**開発者**: [Your Name]
**バージョン**: 1.0.0
**最終更新**: 2024年 