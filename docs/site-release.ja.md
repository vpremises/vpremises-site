# 所有リポジトリからのサイト公開

公開先: https://vpremises.com、Worker `vpremises-site`。`.github/site-release.json` が責務・version・domain・build root・出力を束縛する正本。中央管理repoのcheckoutやcredentialは不要。

## 通常の本番配備

1. 変更をPRでレビューし、必須チェック合格後に保護された `main` にマージする。
2. そのコミットへのpushで起動した `Site acceptance` の初回実行が成功すると、`Release site from successful main CI` が同じコミットから候補を生成する。通常経路にタグは不要。
3. 下記条件と既存の本番レビューを満たしたら、同じアーカイブを既存の本番Workerに配備する。本番ジョブの成功と対象コミット・アーカイブSHA-256・配信ファイルの受入結果を確認する。候補生成や配備ジョブのスキップは本番反映とみなさない。

## mainから配備する条件

- リポジトリ変数 `SITE_DEPLOY_ENABLED=true` と `SITE_AUTO_MAIN_DEPLOY_ENABLED=true` が必要。
- `main` には、バイパスを許可しないリポジトリルールセット、PR必須、`repository-policy`・`site (vpremises)`の必須チェックが必要。
- `site-production-vpremises` Environmentの配備ルールはブランチ `main` を明示的に許可する。既存タグ許可と必須レビューを維持する。Cloudflareの本番ドメインとWorkerの既存の紐付けを確認する。
- 本番Environmentに、`vpremises-site` だけの Individual Workers Editor を付与した `CLOUDFLARE_WORKER_DEPLOY_TOKEN` と、`vpremises.com` の Zone/DNS Read および Workers Metadata Read-Only を付与した `CLOUDFLARE_OBSERVE_TOKEN` を別々に保存する。配備ジョブはCloudflare APIの照合を読み取り用で実行し、Wranglerに渡すCloudflareトークンはWorker専用の配備用だけ。通常経路から旧トークンへの自動切り替えはしない。
- 配備結果が不明なときは公開メタデータ・配備履歴・受入記録を先に照合する。既存実行の再試行は同一版の照合用であり、初回配備を代替しない。

## タグによる例外公開

通常のmain配備とは別経路。別途承認された例外公開では、契約と同じ版のタグ `site/vpremises/v<version>` の初回pushのみを使い、既存Environmentの必須レビューを維持する。この経路のみ既存の `CLOUDFLARE_DEPLOY_TOKEN` を使用する。既存のロールバック記録からの復旧は別操作とする。

成果物と受入記録は90日保存する。長期保存は正式な保管先を使う。

参考: [Cloudflare GitHub Actions](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)、[GitHub Environment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)。

## source CIの確認

マージ後は対象main commitの Site acceptance 成功を確認する。CI実行が見当たらない場合は `gh workflow run site.yml --ref main` で診断できるが、公開に必要なmainへのpush CIの代わりにはしない。必要なpush CIが未取得なら公開を止める。
