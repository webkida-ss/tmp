# GitLab セルフホストと Cursor on EKS

**[設計資料とタスク一覧をまとめてダウンロード（ZIP）](https://github.com/webkida-ss/tmp/raw/refs/heads/main/cursor-on-eks-gitlab/cursor-on-eks-gitlab.zip)**

ZIP を展開し、`cursor-on-eks-gitlab/index.html` をブラウザーで開いてください。サーバーの起動やインストールは不要です。資料同士のリンクを保つため、展開したフォルダのままお使いください。

## 目的別の入口

| 目的 | ZIP 内のファイル |
| --- | --- |
| 全体像と最初の検証手順を知る | `index.html` |
| GitLab の試験 A〜C と常設化を検討する | `docs/gitlab-cursor-plan.html` |
| Cursor on EKS の設計、構築、運用と復旧を読む | `docs/index.html`（本編 8 章・ガイド 4 編） |
| Any-repo、認証、Skills・Rules の渡し方を確認する | `docs/worker-guide.html` |
| Web から Worker が起動する流れを追う | `docs/worker-start-story.html` |
| GitLab 48 件と EKS 31 件の作業・合格条件を検索する | `task.html` |
| EKS の実行順と各段階の判定条件を確認する | `docs/execution.html` |

構成図は GitLab 5 枚、Cursor on EKS 6 枚です。HTML・SVG と図の編集元、タスクの元データ（JSON 2 ファイル）を同梱しています。本文・図・タスクはオフラインでも読めます。外部の公式資料を開く際はインターネット接続が必要です。

設計・検証計画の共有版です。チェック欄は各ブラウザーの個人メモで、実機試験の合格やチームの共有進捗を表しません。タスク一覧から、チェックした ID を JSON で書き出せます。

[GitLab 単体の資料フォルダ](../gitlab-self-hosted/)
