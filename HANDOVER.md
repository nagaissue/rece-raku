# HANDOVER

## 2026-12-25

- 変更したファイル：docs/prior_apps.md（新規）、README.md、HANDOVER.md
- 内容：国内の家計簿アプリ6つ（Zaim、マネーフォワード ME、Dr.Wallet、レシーカ、レシートスキャン、おカネレコ）の調査結果を docs/prior_apps.md にまとめた。README.md のドキュメント一覧に追加
- 次にやること：prior_apps.md の「rece-raku への反映案」を採用するか決める

- 変更したファイル：docs/capture_method.md、docs/requirements.md、docs/screen_design.md、docs/system_architecture.md、docs/tech_stack_list.md、docs/ocr_model.md、README.md、ToDo.md、HANDOVER.md
- 内容：撮影の方法を CameraX から ML Kit の Document Scanner に決定し、各文書に反映。アプリではカメラの許可を求めず、撮影画面を開けないときは手入力にする。OpenCV は Document Scanner の補正だけで足りない場合に追加する。ToDo.md の「撮影の方法」に取り消し線を引き、「Document Scanner の設定」「Room の版の確認」「実機での撮影の確認」を加えた
- 次にやること：Room の版を確かめ、Android Studio でプロジェクトを作る

- 変更したファイル：docs/capture_method.md（新規）、docs/ocr_model.md、docs/requirements.md、docs/tech_stack_list.md、README.md、ToDo.md、HANDOVER.md
- 内容：CameraX と ML Kit の Document Scanner の違いを docs/capture_method.md にまとめた（おすすめは Document Scanner。決定はまだ）。外部の資料をもとにしている capture_method.md・ocr_model.md・requirements.md・tech_stack_list.md に「参考文献」を加えた
- 次にやること：撮影の方法を決め、Document Scanner にする場合は capture_method.md に挙げた文書を直す

- 変更したファイル：docs/ocr_model.md、docs/dev_proc.md、docs/requirements.md、docs/system_architecture.md、docs/tech_stack_list.md、README.md、ToDo.md、HANDOVER.md
- 内容：ML Kit と学習モデルの線引きを docs/ocr_model.md に追加（ML Kit は紙や文字の位置と内容まで、どれが合計金額・日付かの判断はルール、足りない場合に学習モデル）。5回目を「必ず加える」から「欄の選び間違いが多い場合に加える」に変更し、3回目から失敗を2種類に分けて記録することにした。未決事項に「撮影の方法」（CameraX か ML Kit の Document Scanner か）と「学習モデルを加える目安」を加えた
- 次にやること：3回目の設計で撮影の方法を決める

- 変更したファイル：docs/ocr_model.md（新規）、docs/requirements.md、docs/dev_proc.md、docs/system_architecture.md、docs/tech_stack_list.md、README.md、ToDo.md、HANDOVER.md
- 内容：OCR に学習モデルを組み込む方針を反映。学習モデルは合計金額と日付の欄の検出だけを担当し、文字は ML Kit で読む。枠付けは VoTT、学習は Roboflow で行い、モデルはアプリに組み込んで端末の中で動かす。3回目の OCR は ML Kit だけで作り、学習モデルは MVP の後の5回目で加える。作り方を docs/ocr_model.md にまとめ、未決事項と準備の作業を ToDo.md に加えた
- 次にやること：ToDo.md に加えた学習モデルの未決事項を決める。少ない枚数で、枠付けから Android での動作までを試す

## 2026-12-23

- 変更したファイル：.gitignore（新規）、ToDo.md、HANDOVER.md
- 内容：Android Studio・Gradle の生成物、local.properties、署名の鍵などを除く .gitignore を用意した
- 次にやること：Android Studio でプロジェクトを作る

- 変更したファイル：docs/system_architecture.md（新規）、README.md、ToDo.md、HANDOVER.md
- 内容：システム構成図を Mermaid で作成（Fragment・ViewModel・Repository・Room・CameraX・ML Kit・MPAndroidChart・自動バックアップの関係と各要素の役割）。README.md のドキュメント一覧に追加
- 次にやること：ER図

- 変更したファイル：docs/tech_stack_list.md、README.md、ToDo.md、HANDOVER.md
- 内容：tech_stack_list.md の SQLite の用途にカテゴリと支払い方法を加えた。README.md のドキュメント一覧に ToDo.md を加えた

- 変更したファイル：docs/dev_proc.md、docs/project_overview.md、docs/requirements.md、README.md、ToDo.md、HANDOVER.md
- 内容：開発方式をハイブリッド（ウォーターフォール＆アジャイル）から「MVP を取り入れたアジャイル開発」に変更。ウォーターフォールの記述を外し、要件定義・基本設計の文書は最初に一通り作って各回で必要に応じて更新する、システム試験とリリースは MVP の機能がそろったときに行う、とした。繰り返しの期間は決めず、その回の機能ができたら次に進む。MVP の範囲にホーム画面（月カレンダー・日別支出一覧）と分析（統計画面の円グラフ）を加え、繰り返しの計画に2〜4回目の予定（管理画面とタグ → 撮影と OCR → 統計画面）を加えた。自分で使って見つけた改善点を書く「バックログ」の節を ToDo.md に作った
- 次にやること：各回の完了条件を決めるか検討する

- 変更したファイル：docs/screen_list.md → docs/screen_design.md、docs/screen_transition.md（削除）、README.md、ToDo.md、HANDOVER.md
- 内容：画面一覧と画面遷移図を1つのファイル docs/screen_design.md（画面設計）にまとめた。画面遷移図に見出しと短い説明を付けた。README.md のドキュメント一覧を1行にまとめた
- 次にやること：画面一覧に各画面の役割と表示内容を書き足す

## 2026-12-22

- 変更したファイル：docs/dev_proc.md、docs/project_overview.md、README.md、ToDo.md、HANDOVER.md
- 内容：繰り返しの期間（2週間）はまだ決めていなかったため、設計書から「2週間」を外し「繰り返す（1回の期間は未定）」に直した。ToDo.md の未決事項に「繰り返しの期間」を加えた
- 次にやること：繰り返しの期間を決める

## 2026-12-16

- 変更したファイル：docs/requirements.md、docs/screen_list.md、docs/screen_transition.md、docs/dev_proc.md、docs/tech_stack_list.md、README.md、ToDo.md、HANDOVER.md
- 内容：ToDo.md の未決事項の決定を反映。ホーム画面は月のカレンダー（各日に合計金額）にし、日付を押すと新しく加えた日別支出一覧画面に移る。統計画面はタブで週・月・年を切り替え、左右の矢印で前後の期間に移る。タグ管理画面は設定画面の下に移し、設定画面には各管理画面への項目だけを置く（SharedPreferences に保存する設定は MVP では置かない）。OCR で読み取れなかったときは撮り直すか手入力するかを選ぶ。支出を削除したらレシート画像も削除し、使用中のタグを削除したら関連付けも外す。金額は1円〜9,999,999円で、10万円以上は保存前に確認を出す（集計は long で行う）。試験は単体が JUnit、結合が実機での手動。企画書は作らない。1回目は手入力での登録・編集・削除、月カレンダー、日別支出一覧。ToDo.md の該当する事項に取り消し線を引いた
- 次にやること：ToDo.md に加えた未決事項（カレンダーの金額表示、日別支出一覧からの登録）を決める。システム構成図、ER図。Android Studio でのプロジェクト作成

## 2026-12-15

- 変更したファイル：ToDo.md（新規）、HANDOVER.md
- 内容：プロジェクトの現状を分析して ToDo.md を作成。工程ごとの状況、基本設計の残り（システム構成図、ER図）、画面や処理の未決事項、開発の準備、詳細設計、文書の整理をまとめた。リポジトリ名の変更と git remote の URL の修正は済んでいたため、取り消し線を引いた
- 次にやること：ToDo.md の未決事項を決める。README.md のドキュメント一覧に ToDo.md を加える

- 変更したファイル：README.md、HANDOVER.md
- 内容：「主な技術」の表で「撮影・OCR」の行が長く、表の下に空欄ができていたため、「撮影」「OCR」「画像処理」の3行に分けた

- 変更したファイル：README.md、docs/project_overview.md、HANDOVER.md
- 内容：アプリ名を rece-raku に決定。ホーム画面での表示名は「レシラク」、パッケージ名は io.github.nagaissue.receraku。README.md の見出しを「rece-raku（レシラク）」に変更し、アプリ名とパッケージ名を追記。project_overview.md のアプリ名を記入
- 次にやること：ユーザーが GitHub のリポジトリ名を apk-app-dev から rece-raku に変更する。変更後、手元の git remote の URL を新しい名前に直す。基本設計の残り（システム構成図、ER図）

- 変更したファイル：docs/requirements.md、docs/db_table_list.md、docs/screen_list.md、docs/screen_transition.md、docs/tech_stack_list.md、README.md、HANDOVER.md
- 内容：支払い方法は初期セット（現金・QRコード決済）を用意し、支払い方法管理画面（設定画面から移動）で追加・編集・削除できるようにした。使用中のカテゴリを削除したら支出を「その他」に移し、「その他」は削除不可。使用中の支払い方法を削除したら未設定に戻す。使用端末が Android 16 であることを確認済みとして記載し、tech_stack_list.md に minSdk 36 を追加
- 次にやること：テーブル定義書は詳細設計（2週間ごとの繰り返し）の中で作る。アプリ名の決定

- 変更したファイル：docs/requirements.md、docs/db_table_list.md、docs/screen_list.md、docs/screen_transition.md、README.md、HANDOVER.md
- 内容：残りの未決事項の決定を反映。カテゴリは初期セット（食費・日用品・交通費・その他）を用意し、カテゴリ管理画面（設定画面から移動）で追加・編集・削除できる。支出の項目は金額・日付・カテゴリ（必須）と支払い方法・タグ・メモ・レシート画像（任意）で、店名は記録しない（payment_methods テーブルを追加）。対応OSは Android 16 以上（minSdk 36）。カメラの許可がないときは説明と設定画面へのボタンを出し、手入力で続けられる。レシート画像は長辺1600px程度の JPEG に縮小して保存し、自動バックアップには含めない。グラフは MPAndroidChart を使い続ける
- 次にやること：支払い方法の一覧を固定にするか、追加・編集できるようにするかの決定。DBテーブルの項目定義（テーブル定義書）。tech_stack_list.md への minSdk の記載

- 変更したファイル：docs/requirements.md、docs/project_overview.md、docs/db_table_list.md、docs/screen_list.md、docs/screen_transition.md、README.md、HANDOVER.md
- 内容：未決事項の決定を反映。収入と予算は扱わない（支出だけ）。支出ごとにカテゴリを必ず1つ選び、円グラフはカテゴリ別に集計する（categories テーブルを追加）。集計期間は週が日曜始まり、月が1日始まり。撮影は支出登録画面のボタンから始め、レシート画像は支出ごとに保存する。バックアップは Android の自動バックアップを使う。画面遷移図にレシート撮影画面と支出詳細画面を追加し、画面一覧にレシート撮影画面を追加。技術スタック（Java + XML）と GEMINI.md は現状のまま残す
- 次にやること：カテゴリの初期セットと、追加・編集できるようにするかの決定。非機能要件の残り（対応OSのバージョン、カメラ権限の扱い、画像の保存容量）。DBテーブルの項目定義（金額は整数で持つ）。グラフライブラリ（MPAndroidChart は更新が止まっている）を使い続けるかの確認

- 変更したファイル：docs/01_project_overview.md → docs/project_overview.md、docs/02_requirements.md → docs/requirements.md（ファイル名の変更はユーザーが実施）、README.md、HANDOVER.md
- 内容：docs のファイル名から番号を外した変更に合わせて、README.md のドキュメント一覧のリンクを新しいファイル名に修正

- 変更したファイル：docs/dev_proc.md、docs/01_project_overview.md、docs/02_requirements.md、docs/tech_stack_list.md、README.md、HANDOVER.md
- 内容：開発方式をハイブリッドに確定（企画〜基本設計は最初に1回、詳細設計〜結合試験は2週間ごとに繰り返す。試験仕様書は記録のために作成）。OCR を MVP に入れ、読み取る項目は合計金額と日付に決定。OpenCV は必要になったら追加する扱いに変更。要件定義に MVP の範囲を追加
- 次にやること：非機能要件の記入、画面遷移図への支出詳細画面・OCRの流れ（撮影 → 確認・修正 → 保存）の追加、DBテーブルの項目定義（金額は整数で持つ）

- 変更したファイル：README.md、docs/01_project_overview.md、docs/02_requirements.md、docs/tech_stack_list.md、HANDOVER.md
- 内容：ターゲットを「個人ユーザ」から「開発者本人（自分専用）」に変更。レシート撮影はスマートフォンのカメラでアプリ内から行うことを明記
- 次にやること：開発手法（設計は軽めに固めて、実装は2週間単位で繰り返す方式を提案中）と、OCR を MVP に入れるか（入れずに次の段階で入れる案を提案中）を決めて、01_project_overview.md・dev_proc.md・02_requirements.md に反映する

## 2026-12-10

- 変更したファイル：README.md、HANDOVER.md
- 内容：README.md にアプリ概要（目的・主な機能・画面・主な技術・ドキュメント一覧）をまとめた。内容は docs 配下の既存ドキュメントから転記
- 次にやること：アプリ名が決まったら README.md と docs/01_project_overview.md に反映する


- 変更したファイル：CLAUDE.md、GEMINI.md、HANDOVER.md
- 内容：CLAUDE.md・GEMINI.md の AGENTS.md への参照を Markdown リンク `[AGENTS.md](AGENTS.md)` からインポート記法 `@AGENTS.md` に変更（各AIツールが AGENTS.md の内容を自動で読み込むようにするため）。HANDOVER.md を新規作成
- 次にやること：AGENTS.md の記入例にある「第1章の問題作成」を本プロジェクト向けに直す、非機能要件の記入、画面遷移図への支出詳細画面・OCRの流れの追加
