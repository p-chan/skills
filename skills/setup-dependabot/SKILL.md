---
name: setup-dependabot
description: Dependabot を導入する。リポジトリに依存の自動更新を新しく導入するときに使う。
---

# Dependabot の導入

次の状態にする。設定の内容は dependabot スキルに沿って決める。

- `.github/dependabot.yml` の `updates` に、リポジトリで使っているエコシステムのうち、Dependabot が対応しているものがすべてある
- リポジトリで、依存関係グラフ、Dependabot alerts、Dependabot security updates が有効になっている
- 自動マージを有効にするかが決まり、その結果に沿って設定されている

`.github/dependabot.yml` がすでにあるときや、Renovate を導入済みのときは、変更せずにユーザーに報告する。

## 完了報告

追加したエコシステム、選んだ頻度とその理由、自動マージの対象（有効にしなかったときや、対象から外した依存があるときはその理由）をユーザーに報告する。Dependabot が対応していない依存があるときは、手動で更新する必要があることも伝える。

自動マージを有効にしたときは、実際に動くかは最初の Dependabot の PR で確認が必要だと伝える。`.github/dependabot.yml` とワークフローは、デフォルトブランチにマージされるまで有効にならないことも伝える。
