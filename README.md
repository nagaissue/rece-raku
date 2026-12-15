# apk-app-dev

レシートをOCRで読み取って支出を記録・分析する、自分専用のAndroidアプリです（アプリ名は未定）。

## アプリ概要

| 項目 | 内容 |
|---|---|
| 目的 | レシートOCRを利用した支出管理 |
| ターゲット | 開発者本人（自分専用。一般への配布は予定しない） |
| 対応OS | Android |
| 開発方式 | ハイブリッド（設計は最初に1回で決め、実装と試験は2週間ごとに繰り返す） |
| 状況 | 設計中（ソースコードは未作成） |

## 主な機能

| 機能 | 内容 |
|---|---|
| レシート読み取り | レシートをスマートフォンのカメラで撮影し、OCRで合計金額と日付を読み取る |
| 支出管理 | 支出の登録・編集・削除 |
| タグ | タグの登録・編集・削除。支出にタグを付けて分類する |
| 分析 | 週別・月別・年別の支出を円グラフで表示する |

## 画面

ホーム画面から各画面へ移動します。

- ホーム画面
- 支出登録画面
- 支出詳細画面
- タグ管理画面
- 統計画面
- 設定画面

## 主な技術

| 分野 | 技術 |
|---|---|
| 言語 | Java |
| UI | Single Activity + Fragment + XML、Navigation Component |
| アーキテクチャ | MVVM |
| データ保存 | Room（SQLite）、SharedPreferences |
| 撮影・OCR | CameraX、ML Kit Text Recognition、OpenCV（画像の前処理。必要になったら追加） |
| グラフ | MPAndroidChart |
| 開発環境 | Android Studio、Gradle |

詳しくは [技術スタック一覧](docs/tech_stack_list.md) を参照してください。

## ドキュメント

| ドキュメント | 内容 |
|---|---|
| [アプリ概要](docs/01_project_overview.md) | 目的・ターゲット・特徴 |
| [要件定義](docs/02_requirements.md) | 機能要件・非機能要件 |
| [画面一覧](docs/screen_list.md) | 画面の一覧 |
| [画面遷移図](docs/screen_transition.md) | 画面間の移動 |
| [DBテーブル一覧](docs/db_table_list.md) | テーブルと用途 |
| [技術スタック一覧](docs/tech_stack_list.md) | 使用する技術と用途 |
| [開発工程](docs/dev_proc.md) | 工程と主な成果物 |
