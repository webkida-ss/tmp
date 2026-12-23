# GitLab セルフホストと Cursor の接続計画

GitLab EE を 1 台で試し、Cursor Web から非公開プロジェクトに変更を送るまでの設計案です。実環境での構築・疎通試験は未実施です。

**ブラウザーで読むには** リポジトリをダウンロードし、このフォルダーの `gitlab-cursor-plan.html` を開きます。`assets/` と `figures/` を同じ階層に置いたままにしてください。図や解説はオフラインでも読めます。

## 収録資料

| 資料 | 確認できること |
| --- | --- |
| [接続計画](gitlab-cursor-plan.html) | GitLab EE と契約条件、VPN、Worker 経由と OAuth 標準連携の試験手順 |
| [AWS 上の GitLab セルフホスト設計](gitlab-self-hosted.html) | EC2・EBS・内部 ALB、アクセス制御、監視、バックアップと復旧 |
| [Worker 起動の流れ](worker-start-story.html) | Cursor Web の依頼から EKS 上での処理開始まで |
| [検証・運用タスク 48 件](gitlab-tasks.json) | 各作業の前提、合格条件、残す証跡、実施状況 |

## どこまで試すか

| フェーズ | 目的 | 対応タスク |
| --- | --- | --- |
| 1 | GitLab EE の Free 機能で、手元の Cursor から作業ブランチへの push と MR を確認する | GL01〜GL13 |
| 2 | 社内側の Worker 1 台に Web から作業を依頼し、差分とコミットを確認する | GL14〜GL18 |
| 3 | OAuth でプロジェクトを同期し、ボットによる MR 作成と webhook の受信を確認する | GL19〜GL22、併用時は GL23 |
| 4 | 新しい EC2 に常設環境を構築し、復旧と切り戻しを試してから 1 件ずつ移行する | GL26〜GL40、拡張は GL41〜GL48 |

フェーズ 2 と 3 は目的に合わせて選べます。検証を終えたら中断時も含めて GL24・GL25 を実施し、認証情報を失効させて検証環境を撤去します。

## 設計図

各図の HTML 版では通信経路や補足説明を確認できます。編集用の JSON は [figures/sources](figures/sources/) にあります。

### A　最小構成

![開発端末から検証用 Linux VM 上の GitLab EE へ接続する構成](figures/gitlab-lab.svg)

[最小構成図の HTML 版](figures/gitlab-lab.html)

### B　Worker 経由の AWS 運用例

![EKS の Worker、内部 ALB、GitLab EC2、EBS と S3 の接続経路](figures/gitlab-aws.svg)

[AWS 構成図の HTML 版](figures/gitlab-aws.html)

### C　OAuth 標準連携

![ユーザー認証、GitLab との同期、webhook による通知の順序](figures/gitlab-integration.svg)

[通信図の HTML 版](figures/gitlab-integration.html)

### 導入と移行

![実施する試験の選択、解除・撤去、常設化、移行と拡張の判断](figures/gitlab-rollout.svg)

[導入計画図の HTML 版](figures/gitlab-rollout.html)

図の表示には [Archify](https://github.com/tt-a1i/archify) を使用しています。[表示コードのライセンス](figures/ARCHIFY-LICENSE.txt)
