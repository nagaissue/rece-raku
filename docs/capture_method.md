# 撮影の方法の比較

レシートの撮影には **ML Kit の Document Scanner** を使う（2026-12-25 に決定）。この文書には、CameraX との違いと決めた理由を残す。違いは 2026-12-25 時点の公式資料をもとにまとめた。

## 一言でいうと

- **CameraX**：カメラを使う画面を自分で作るための部品。自由に作れるが、輪郭検出や傾き補正は付いていない
- **Document Scanner**：書類を撮るための完成した画面。輪郭検出から補正まで任せられるが、画面は自由に作れない

どちらも撮影までを担当する。文字の読み取りには、どちらの場合も ML Kit Text Recognition を使う。

## 違い

| 項目 | CameraX | Document Scanner |
|---|---|---|
| 撮影画面 | 自分で作る（プレビュー用の部品 PreviewView はある） | 用意された画面を呼び出す。設定できるのは、画像の取り込みの可否・ページ数・出力形式・モード |
| 輪郭検出・切り抜き | 公式資料に記載なし。必要なら OpenCV などで作る | あり（自動撮影もできる） |
| 傾きの補正 | 公式資料に記載なし。必要なら OpenCV などで作る | あり |
| 影や汚れの除去 | 公式資料に記載なし | あり（モードによる） |
| 保存済みの画像の取り込み | 別に作る | あり（設定で切り替え） |
| 結果の受け取り | 撮影した画像をアプリで受け取る | JPEG か PDF のファイルの場所（URI）を受け取る |
| カメラの権限 | アプリで許可を求める | アプリでの許可は不要 |
| 処理する場所 | 端末の中 | 端末の中 |
| 必要なもの | アプリに入れるライブラリだけ | Google Play 開発者サービスと、1.7GB 以上のメモリ。初回は部品のダウンロードを待つことがある |
| Java での利用 | できる | できる |
| Android 16 での利用 | できる | できる |

## このアプリでの向き不向き

| 観点 | CameraX | Document Scanner |
|---|---|---|
| 作る量 | 多い（撮影画面、権限の説明、必要なら傾き補正） | 少ない（呼び出しと結果の受け取り） |
| OCR の精度 | 撮り方の影響を受けやすい | 背景を除き、傾きを直した画像を渡せるため、良くなる見込み（実機で確認が必要） |
| 画面の自由度 | 高い | 低い |
| 学べること | カメラの扱い方を学べる | 少ない |

## 決めた理由

このアプリで必要なのは、レシートを読み取りやすい画像にすることで、撮影画面を独自に作る必要は今のところないため。

次のどれかに当てはまることが分かったら、CameraX への変更を検討する。

- 長いレシートや薄い紙のレシートなど、実機で試してうまく撮れないものが多い
- 撮影中に読み取り結果を重ねて表示するなど、独自の撮影画面が必要になった

## 参考文献

- [CameraX の概要（Android Developers）](https://developer.android.com/media/camera/camerax)
- [CameraX のアーキテクチャ（Android Developers）](https://developer.android.com/media/camera/camerax/architecture)：権限と PreviewView
- [CameraX での写真の撮影（Android Developers）](https://developer.android.com/media/camera/camerax/take-photo)
- [Document Scanner の概要（ML Kit）](https://developers.google.com/ml-kit/vision/doc-scanner)：機能、権限、処理する場所
- [Android での Document Scanner の使い方（ML Kit）](https://developers.google.com/ml-kit/vision/doc-scanner/android)：設定項目、結果の受け取り方、必要な条件
