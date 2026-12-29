---
name: dependabot
description: Dependabot の設定を書く・見直す。`.github/dependabot.yml` や Dependabot の自動マージを作成・変更するときに使う。
---

# Dependabot

レビューしやすく、CI が落ちても原因を切り分けられる範囲で更新をまとめ、PR の数を減らす。破壊的変更は一つずつレビューできるようにし、脆弱性の修正は遅らせない。設定で迷ったときは、この方針に沿って選ぶ。

## 頻度

`schedule.interval` は、変化の速いリポジトリは `weekly`、安定したリポジトリは `monthly` にする。

ここでいう変化と安定は、依存ではなくリポジトリ自体の、今後の機能追加やバグ修正の頻度の見込みのこと。月に数個以上なら変化、月に 1 個以下なら安定とみなす。依存の変化が速くても、minor と patch はグループで一つの PR にまとまるので、PR の数はあまり変わらない。

コミット履歴は、Dependabot を導入する初期開発の直後は活発に見えやすいので、判断材料にせず、今後の見込みをユーザーに確認する。

頻度を下げても、脆弱性の修正は遅れない。セキュリティアップデートは、修正版に更新できるときは、`schedule` を待たずに PR になる。ただし、Dependabot security updates が有効なときに限る。

クールダウンは既定の 3 日を使い、`cooldown` は書かない。

## グループ

各エコシステムで、minor と patch は一つの PR にまとめ、major はグループに入れず依存ごとの PR にする。major は破壊的変更を伴うので、複数をまとめると失敗しやすく、どの依存が原因かも分かりにくい。

```yaml
groups:
  minor-and-patch:
    update-types:
      - minor
      - patch
```

このグループの対象は通常のバージョンアップデートだけで、セキュリティアップデートは別の PR になる。

モノレポでは、`directories` で対象のディレクトリを並べ、グループに `group-by: dependency-name` を指定する。同じ依存の更新が、全ディレクトリで一つの PR になる。

PR の数は、グループと頻度で抑える。`open-pull-requests-limit` は PR の数に上限をかけるだけで、PR が大量に来る原因は解決しないので使わない。

### グループを分ける

グループは上の構成から始め、問題が起きてから分ける。

- 特定の依存がグループの PR を繰り返し失敗させるときは、`exclude-patterns` で外して単独の PR にする
- グループの PR が大きくてレビューしきれないときは、`dependency-type` や `patterns` で名前付きのグループに分ける

## 自動マージ

PR で CI が動き、そのジョブがデフォルトブランチのルールセットで必須チェックになっているときだけ、自動マージを提案する。自動マージは必須チェックが通るのを待つ仕組みなので、必須チェックがないと CI を待たずにマージされる。GitHub Free の private リポジトリはルールセットに対応していないので、提案しない。

条件を満たすときは、minor と patch をすべて自動マージする構成を基本にする。手動でマージする更新は放置されやすく、脆弱性の修正も遅れるからである。

ただし、必須チェックは PR の CI で動く依存しか検証しない。リリースやデプロイだけで使うアクションなどは、壊れていても CI が通る。このような依存も、マージ後の故障にすぐ気づけて、revert で元に戻せるなら自動マージに含める。どちらかを満たさない依存は、`exclude-patterns` でグループから外し、自動マージの対象からも外して手動でマージする。

必須チェックで何を検証すれば十分かは、リポジトリによって異なる。必須チェックが検証している内容（フォーマット、リント、型チェック、テスト、ビルドなど）と、検証できない依存、その故障に気づく方法と戻し方をユーザーに示し、中身を見ずにマージしてよいかを確認する。ユーザーが認めた範囲だけ有効にする。

有効にするときは、次の状態にする。

- リポジトリで auto-merge が許可されている
- github-actions スキルに沿って書いたワークフローが、Dependabot の PR で auto-merge を有効にする

ワークフローは、PR の作成者が `dependabot[bot]` で、`dependabot/fetch-metadata` の `update-type` が `version-update:semver-minor` か `version-update:semver-patch` の PR だけを対象にする。手動でマージすると決めた依存があるときは、その依存を含む PR も条件で除く。グループから外しただけでは、単独の PR が自動マージされる。Docker のダイジェストだけの更新などでは `update-type` が空になるので、「major 以外」を条件にすると、種類を判別できない更新までマージされる。セキュリティアップデートにも同じ条件を適用し、major と判別できない更新は手動でマージする。マージ方式は、リポジトリで許可されているものに揃える。

### トークン

auto-merge を有効にするトークンは、次の表で選ぶ。

| リポジトリ | トークン |
| --- | --- |
| マージ後に動かす必要があるワークフロー（リリース、デプロイなど）がある | GitHub App |
| マージキューを使う | GitHub App |
| 継続的に複数人がコントリビュートしている | GitHub App |
| 上のどれにも当てはまらない | `GITHUB_TOKEN` |

`GITHUB_TOKEN` で有効にした auto-merge のマージでは、デフォルトブランチへの push で動くワークフローが起動せず、マージキューにも PR を追加できない。GitHub App なら、マージ直後にリリースなどが動くので、PR の CI で検証できない依存の故障にもすぐ気づける。

それでも多くのリポジトリでは `GITHUB_TOKEN` で足りる。PR の CI が、PR をその時点のデフォルトブランチにマージした状態をテストしているからである。

継続的に複数人がコントリビュートしているときは足りない。PR の CI が通ったあとに別の PR がマージされ、コンフリクトしない変更どうしの組み合わせで壊れることがあるので、デフォルトブランチの CI で検知する。マージ前にブランチを最新にすることを必須にしても防げるが、auto-merge はブランチを最新にしないので、デフォルトブランチが進むたびに PR が止まり、自動マージの意味が薄れる。

GitHub App の秘密鍵は、Dependabot secrets に登録する。Dependabot の PR で動くワークフローは、Actions secrets を読めない。同じ鍵を Actions secrets にも登録しているときは、鍵を更新するたびに両方を差し替える。

p-chan が所有するリポジトリでは、[p-chan-dependencies](https://github.com/settings/apps/p-chan-dependencies) を使う。Client ID は Actions variables の `DEPENDENCIES_APP_CLIENT_ID` に、秘密鍵は `DEPENDENCIES_APP_PRIVATE_KEY` に登録する。秘密鍵は [1Password](https://start.1password.com/open/i?a=LM5F3GUMXZESHA52XDBWU2IBH4&h=my.1password.com&i=rtpjkphuz4evfodgp6fhyw3mvu&v=qmldmb6wi6rv7qu5sxemwffyv4) にある。

### ワークフローファイルを変更する PR

`github-actions` の更新のようにワークフローファイルを変更する PR は、トークンに `workflows` 権限がないと、auto-merge の有効化に失敗したり、有効にしたあとで解除されたりすることがある。ブランチがデフォルトブランチより古いときだけ起きるという報告と、常に起きるという報告があり、公式の説明は見つかっていない。

拒否されたときは、PR に `@dependabot rebase` とコメントして再試行し、それでもマージされなければ手動でマージする。繰り返すときは、GitHub App に Workflows の書き込み権限を付け、ワークフローで発行するトークンにも `permission-contents: write`、`permission-pull-requests: write`、`permission-workflows: write` を指定することをユーザーに提案する。`permission-*` を一つでも指定すると、トークンの権限は指定したものだけになる。`GITHUB_TOKEN` には Workflows の権限を付けられない。権限を付けると、鍵が漏れたときに、App をインストールしたすべてのリポジトリのワークフローを書き換えられるようになるので、最初からは付けない。
