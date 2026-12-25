# rece-raku（レシラク）

レシートを撮るだけで支出の記録が楽になる、自分専用のAndroidアプリです。OCRで読み取った内容をもとに、支出を記録・分析します。

## アプリ概要

| 項目 | 内容 |
|---|---|
| アプリ名 | rece-raku（ホーム画面での表示名は「レシラク」） |
| パッケージ名 | io.github.nagaissue.receraku |
| 目的 | レシートOCRを利用した支出管理 |
| ターゲット | 開発者本人（自分専用。一般への配布は予定しない） |
| 対応OS | Android 16 以上 |
| 開発方式 | MVP を取り入れたアジャイル開発（機能ごとに設計・実装・試験を繰り返す。1回の期間は決めない） |
| 状況 | 設計中（ソースコードは未作成） |

## 主な機能

| 機能 | 内容 |
|---|---|
| レシート読み取り | レシートをスマートフォンのカメラで撮影し、OCRで合計金額と日付を読み取る |
| 支出管理 | 支出の登録・編集・削除。支出ごとにカテゴリを1つ選び、支払い方法とメモも記録できる（収入と予算は扱わない） |
| カテゴリ | 初期セット（食費・日用品・交通費・その他）を用意し、追加・編集・削除ができる |
| 支払い方法 | 初期セット（現金・QRコード決済）を用意し、追加・編集・削除ができる |
| タグ | タグの登録・編集・削除。支出にタグを付けて分類する |
| 分析 | 週別・月別・年別の支出を、カテゴリ別の円グラフで表示する |

## 画面

ホーム画面から各画面へ移動します。

- ホーム画面（月のカレンダーを表示）
- 日別支出一覧画面（カレンダーの日付から移動）
- 支出登録画面
- レシート撮影画面（ML Kit Document Scanner の画面を呼び出す）
- 支出詳細画面
- 統計画面
- 設定画面
- カテゴリ管理画面（設定画面から移動）
- 支払い方法管理画面（設定画面から移動）
- タグ管理画面（設定画面から移動）

## 主な技術

| 分野 | 技術 |
|---|---|
| 言語 | Java |
| UI | Single Activity + Fragment + XML、Navigation Component |
| アーキテクチャ | MVVM |
| データ保存 | Room（SQLite）、SharedPreferences |
| 撮影 | ML Kit Document Scanner |
| OCR | ML Kit Text Recognition、学習モデル（VoTT と Roboflow で作成。MVP の後、必要になったら追加） |
| 画像処理 | OpenCV（必要になったら追加） |
| グラフ | MPAndroidChart |
| 開発環境 | Android Studio、Gradle |

詳しくは [技術スタック一覧](docs/tech_stack_list.md) を参照してください。

## ドキュメント

| ドキュメント | 内容 |
|---|---|
| [ToDo](ToDo.md) | 工程ごとの状況・未決事項・やること |
| [アプリ概要](docs/project_overview.md) | 目的・ターゲット・特徴 |
| [先行事例の調査](docs/prior_apps.md) | 国内の家計簿アプリの比較と、rece-raku への反映案 |
| [要件定義](docs/requirements.md) | 機能要件・非機能要件 |
| [画面設計](docs/screen_design.md) | 画面の一覧と画面遷移図 |
| [システム構成図](docs/system_architecture.md) | 画面・ViewModel・データ・撮影と OCR の関係 |
| [撮影の方法の比較](docs/capture_method.md) | CameraX と Document Scanner の違いと、Document Scanner に決めた理由 |
| [OCR の学習モデル](docs/ocr_model.md) | ML Kit との線引き、学習モデルの作り方とアプリへの組み込み方 |
| [DBテーブル一覧](docs/db_table_list.md) | テーブルと用途 |
| [技術スタック一覧](docs/tech_stack_list.md) | 使用する技術と用途 |
| [開発工程](docs/dev_proc.md) | 工程と主な成果物・試験の方法・繰り返しの計画 |
