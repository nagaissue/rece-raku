# システム構成図

MVVM で、画面（Fragment）・ViewModel・データ（Repository）を分ける。撮影と OCR は端末の中だけで行い、サーバーは使わない。

点線の枠の学習モデルは、欄の選び間違いが多い場合に、MVP がそろった後に加える（それまでは ViewModel から ML Kit に画像を直接渡し、読み取った文字と位置から、ルールで合計金額と日付を選ぶ）。学習モデルは PC と Roboflow で作り、できたモデルをアプリに組み込む（[OCR の学習モデル](ocr_model.md) を参照）。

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
        CAM["ML Kit Document Scanner（撮影画面・切り抜き・傾き補正）"]
        DET["学習モデル（合計金額・日付の欄の検出）"]
        OCR["ML Kit Text Recognition（日本語モデル）"]
        style DET stroke-dasharray: 5 5
    end

    FR -->|操作と撮影した画像を伝える| VM
    VM -->|LiveData で表示を更新| FR
    VM --> REPO
    FR -->|撮影画面を呼び出す| CAM
    CAM -->|撮影した画像の場所（URI）| FR
    VM -->|画像を渡す| OCR
    VM -.->|画像を渡す（必要な場合）| DET
    DET -.->|切り出した欄| OCR
    OCR -->|読み取った文字と位置| VM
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
| ML Kit Document Scanner | レシートの撮影画面の表示、輪郭検出・切り抜き・傾き補正。支出登録画面の Fragment から呼び出し、撮影した画像を JPEG で受け取る（選んだ理由は [撮影の方法の比較](capture_method.md) を参照） |
| ML Kit Text Recognition | 撮影した画像から文字とその位置を読み取る。その結果からルールで合計金額と日付を選び、支出登録画面に表示する |
| 学習モデル（必要な場合） | 撮影した画像から合計金額と日付の欄の位置を見つける。文字は読まず、切り出した欄を ML Kit に渡す |
| MPAndroidChart | 統計画面でカテゴリ別の円グラフを描く |
| Android の自動バックアップ | SQLite のデータを Google アカウントにバックアップする |

- クラスの名前や分け方（画面ごとに ViewModel を作るか など）は、各回の詳細設計（クラス図）で決める
