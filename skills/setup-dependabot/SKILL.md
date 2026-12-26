---
name: setup-dependabot
description: Dependabot を導入する。リポジトリに依存の自動更新を新しく導入するときに使う。
---

# Dependabot の導入

次の状態にする。設定の内容は dependabot スキルに沿って決める。

- `.github/dependabot.yml` の `updates` に、リポジトリで使っているすべてのエコシステムがある
- リポジトリで、依存関係グラフ、Dependabot alerts、Dependabot security updates が有効になっている
- 自動マージを有効にするかが決まり、その結果に沿って設定されている

`.github/dependabot.yml` がすでにあるときや、Renovate を導入済みのときは、変更せずにユーザーに報告する。

## 完了報告

追加したエコシステム、選んだ頻度とその理由、自動マージを有効にしたか（有効にしなかったときはその理由）をユーザーに報告する。設定はデフォルトブランチにマージされるまで有効にならないことも伝える。
