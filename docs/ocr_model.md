# OCR の学習モデル

レシート画像から「合計金額」と「日付」の欄を見つける学習モデル（物体検出モデル）の作り方と、アプリへの組み込み方をまとめる。

## 方針

- 学習モデルは欄の位置を見つけるだけで、文字は読まない。見つけた欄を切り出し、文字は ML Kit で読み取る
- 学習モデルはアプリに組み込み、端末の中だけで動かす。撮影したレシートの読み取りに Roboflow の API は使わない
- 3回目の繰り返しでは、ML Kit とルール（下の「ML Kit との線引き」を参照）で OCR を作る。学習モデルは、欄の選び間違いが多い場合だけ、MVP がそろった後の5回目で加える（[開発工程](dev_proc.md) の「繰り返しの計画」を参照）

## ML Kit との線引き

ML Kit は「どこに紙や文字があるか」までを担当する。「どれが合計金額・日付の欄か」という意味の判断は ML Kit ではできないため、まずルールで行い、足りない場合に学習モデルを使う。

| やること | 担当 | 補足 |
|---|---|---|
| レシートの輪郭検出・切り抜き・傾き補正 | [ML Kit の Document Scanner](https://developers.google.com/ml-kit/vision/doc-scanner) | 学習は不要。撮影もこの画面で行う（[撮影の方法の比較](capture_method.md) を参照） |
| 文字の内容と位置の取得 | [ML Kit の Text Recognition](https://developers.google.com/ml-kit/vision/text-recognition/v2) | 行や単語などの単位で、文字と座標が返る |
| 合計金額・日付の欄の判断 | ルール。足りない場合は学習モデル | ML Kit の物体検出の標準の分類は食品・植物などの大まかなもので、レシートの欄は区別できない |

### ルールの例

- 合計金額：「合計」と同じ高さにある金額を選ぶ。「小計」「お預り」「お釣り」の金額は除く
- 日付：`2026年12月25日` や `2026/12/25` のような形の文字を探す

### 学習モデルを加えるかの判断

3回目から、読み取りに失敗したレシートを次の2つに分けて記録し、4回目が終わったときに判断する。

| 失敗の種類 | 例 | 対応 |
|---|---|---|
| 欄の選び間違い | 文字は読めているが、「お預り」の金額を合計にした | ルールを直す。それでも多い場合は学習モデルを加える |
| 文字の読み間違い | 「8」を「3」と読んだ | 撮り方・傾き補正・画像の前処理を見直す。学習モデルで欄を見つけても、あまり改善しない |

## 使うツール

| ツール | 用途 | 注意点 |
|---|---|---|
| [VoTT](https://github.com/microsoft/VoTT) | PC でレシート画像の欄を四角で囲み、ラベルを付ける（枠付け） | 2021年12月に開発が終わっており、不具合は直らない。使えなくなったときは Roboflow の枠付け機能で代える |
| [Roboflow](https://app.roboflow.com/) | 枠付けした画像の取り込み・管理、モデルの学習 | 無料プランでは新しいプロジェクトが公開になる場合があるため、作成時に非公開（Private）を選ぶ |

VoTT の使い方は [VoTT の解説記事](https://sleepless-se.net/2019/06/21/how-to-use-vott/)（2019年の記事）を参照する。

## ラベル

| ラベル | 囲む範囲 |
|---|---|
| `total` | 合計金額の欄 |
| `date` | 購入日の欄 |

## モデルを作る流れ

```mermaid
graph LR
    A[レシート画像を集める] --> B[VoTT で枠付け]
    B -->|VoTT JSON または Pascal VOC| C[Roboflow に取り込む]
    C --> D[Roboflow で学習]
    D --> E[モデルを書き出す]
    E --> F[Android で動く形式にする]
    F --> G[アプリに組み込む]
```

1. レシート画像を集める。店名・住所・カード番号の一部など、外に出したくない情報は枠付けの前に塗りつぶす
2. VoTT で `total` と `date` の欄を囲む。書き出しの前に必ず保存する（保存しないと、成功と表示されてもファイルが作られないことがある）
3. 書き出したファイルと画像を Roboflow に取り込む
4. Roboflow で画像を学習用・検証用・テスト用に分け、学習する
5. モデルを書き出し、Android で動く形式にしてアプリに入れる

## アプリでの読み取りの流れ（学習モデルを加えた場合）

```mermaid
graph LR
    A[撮影した画像] --> B[学習モデルで欄を検出]
    B --> C[欄を切り出す]
    C --> D[ML Kit で文字を読む]
    D --> E[金額・日付に変換]
    E --> F[支出登録画面で確認・修正]
```

## 作ったモデルを組み込むかの判断

同じテスト用のレシート画像で、ML Kit とルールだけの場合と学習モデルを加えた場合の正解率（合計金額・日付）を比べる。学習に使った画像はテストに使わない。良くならなければ、学習モデルは組み込まない。

## 未決事項

画像の枚数やモデルの種類など、まだ決まっていないことは [ToDo.md](../ToDo.md) の「未決事項」にまとめる。

## 参考文献

- [Document Scanner の概要（ML Kit）](https://developers.google.com/ml-kit/vision/doc-scanner)
- [Text Recognition v2（ML Kit）](https://developers.google.com/ml-kit/vision/text-recognition/v2)：返される文字と座標の単位、日本語への対応
- [Object Detection（ML Kit）](https://developers.google.com/ml-kit/vision/object-detection)：標準の分類の種類
- [VoTT のリポジトリ（GitHub）](https://github.com/microsoft/VoTT)：書き出しの形式、開発の終了
- [VoTT の使い方の解説記事](https://sleepless-se.net/2019/06/21/how-to-use-vott/)：枠付けの手順、書き出しの前に保存が必要なこと
- [Roboflow のドキュメント](https://docs.roboflow.com/)
- [Roboflow が対応する枠付けの形式](https://roboflow.com/formats)：VoTT JSON と Pascal VOC の取り込み
- [Roboflow の料金](https://roboflow.com/pricing)：無料プランの範囲、プロジェクトの公開範囲
