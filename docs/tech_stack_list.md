# 技術スタック一覧

| 設計分野 | 技術 | 用途 |
|----------|----------|----------|
| 開発言語 | Java | Androidアプリ本体の開発 |
| 対応OS | Android 16 以上（minSdk 36） | 使用するスマートフォンに合わせる |
| UI | Single Activity + Fragment + XML | 画面構成・画面表示 |
| 画面遷移 | Navigation Component | Fragment間の画面遷移管理 |
| アーキテクチャ | MVVM | UI・業務ロジック・データアクセスの分離 |
| データベース | Room | SQLiteへのアクセスを抽象化するORM |
| データベース | SQLite | 支出・カテゴリ・支払い方法・タグのデータの永続化 |
| ローカルデータ管理 | SharedPreferences | アプリ設定やユーザー設定の保存（MVP では保存する設定がないため使わない。必要になったら使う） |
| カメラ | CameraX | スマートフォンのカメラによるレシート撮影 |
| 画像処理 | OpenCV（必要になったら追加） | 傾き補正、ノイズ除去などの前処理。ML Kit だけで精度が足りない場合に導入する |
| OCR | ML Kit Text Recognition（日本語モデル） | レシート画像から文字認識（合計金額・日付） |
| グラフ描画 | MPAndroidChart | 円グラフによる支出分析結果の可視化 |
| 単体試験 | JUnit | 集計や入力チェックなどのロジックの自動試験 |
| ログ管理 | Android Log（Logcat） | デバッグログ・エラーログ出力 |
| バージョン管理 | Git | ソースコードの変更履歴管理 |
| ソースコード管理 | GitHub | クラウド上でのソースコード・ドキュメント管理 |
| エディタ | Visual Studio Code（VS Code） | ソースコード編集、Git操作、設計書管理 |
| 開発環境 | Android Studio | Androidアプリ開発、デバッグ、APK生成 |
| ビルドツール | Gradle | 依存関係管理、ライブラリ導入、ビルド自動化 |
