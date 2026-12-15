# HANDOVER

## 2026-12-15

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
