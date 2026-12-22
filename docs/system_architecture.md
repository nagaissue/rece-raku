# システム構成図

MVVM で、画面（Fragment）・ViewModel・データ（Repository）を分ける。撮影と OCR は端末の中だけで行い、サーバーは使わない。

```mermaid
graph TD
    subgraph UI["UI（View）"]
        MA["MainActivity（Single Activity）"]
        NAV["Navigation Component"]
        FR["各画面の Fragment + XML レイアウト"]
        CHART["MPAndroidChart（統計画面の円グラフ）"]
        MA --> NAV --> FR
        FR --> CHART
    end

    subgraph VMG["ViewModel"]
        VM["各画面の ViewModel"]
    end

    subgraph DATA["データ"]
        REPO["Repository"]
        DAO["Room（DAO・Entity）"]
        DB[("SQLite")]
        IMG["レシート画像（アプリ専用領域の JPEG）"]
        REPO --> DAO --> DB
        REPO --> IMG
    end

    subgraph CAMOCR["撮影・OCR"]
        CAM["CameraX"]
        OCR["ML Kit Text Recognition（日本語モデル）"]
    end

    FR -->|操作を伝える| VM
    VM -->|LiveData で表示を更新| FR
    VM --> REPO
    FR -->|レシート撮影画面| CAM
    CAM -->|撮影した画像| VM
    VM -->|画像を渡す| OCR
    OCR -->|読み取った文字| VM
    DB -.->|Android の自動バックアップ| BK["Google アカウント"]
```

## 各要素の役割

| 要素 | 役割 |
|---|---|
| MainActivity | アプリで唯一の Activity。画面の切り替えは Navigation Component に任せる |
| Fragment + XML | 画面の表示と、ユーザーの操作の受け付け。処理は ViewModel に任せる |
| ViewModel | 画面に出すデータを持ち、LiveData で Fragment に知らせる。入力チェックや集計もここで呼ぶ |
| Repository | データの読み書きの窓口。ViewModel は Room や画像ファイルを直接触らない |
| Room / SQLite | 支出・カテゴリ・支払い方法・タグの保存（テーブルは [DBテーブル一覧](db_table_list.md) を参照） |
| レシート画像 | 長辺1600px程度の JPEG に縮小して、アプリ専用の領域に保存する。自動バックアップには含めない |
| CameraX | レシート撮影画面でのカメラのプレビューと撮影 |
| ML Kit Text Recognition | 撮影した画像から文字を読み取る。合計金額と日付を取り出して支出登録画面に表示する |
| MPAndroidChart | 統計画面でカテゴリ別の円グラフを描く |
| Android の自動バックアップ | SQLite のデータを Google アカウントにバックアップする |

- クラスの名前や分け方（画面ごとに ViewModel を作るか など）は、各回の詳細設計（クラス図）で決める
