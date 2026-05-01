# Random Bomber

リポジトリには使用されていない不要な機能が残ってしまうことがよくあります。
Random Bomber はリポジトリにランダムに 💣 を落とし、爆風に巻き込まれた機能を消し飛ばす PR を作成する GitHub Action です。

## 動作

1. リポジトリ内のファイルからランダムに１行選択。コメントや閉じ括弧などコードのロジックと関係のない行であれば再抽選。
3. その行が実装している機能をコードベース全体を理解し 2-4 文の説明にまとめる。
4. ブランチを作成してその機能を削除する。
5. `gh pr create` で PR を作成。PRタイトルは `remove: ` で始める。
6. 結果を Action outputs として返す。

チームの誰かが PR を merge すれば削除、close すれば保留です。

## セットアップ

利用したいリポジトリで以下を行います。

### 1. Secrets を登録

リポジトリ Settings → Secrets and variables → Actions に追加:

- `ANTHROPIC_API_KEY` — Anthropic API key
- (任意) 通知用のトークン。例: Slack 通知をするなら `SLACK_BOT_TOKEN`(scope: `chat:write`)

### 2. ワークフローを追加

`.github/workflows/random-bomber.yml` に [`examples/workflow.yml`](examples/workflow.yml) をコピー。
平日 09:00 JST に毎日 1 ファイルを選んで PR を作ります。
サンプルには **Slack / Microsoft Teams / Discord / Email(SMTP)/ GitHub Issue** の
5 種類の通知ステップが含まれています。使うものだけ残して、不要なものは削除してください。

## Inputs

| Name                | Required | Default               | 説明                                                              |
| ------------------- | -------- | --------------------- | ----------------------------------------------------------------- |
| `ignore`            | no       | `""`                  | 除外する glob パターン(カンマ区切り)                              |
| `base`              | no       | repo default          | 削除ブランチを切る元のブランチ                                    |
| `title-format`      | no       | `remove: {feature}`   | PR タイトルのテンプレート。`{feature}` が機能名に置換される       |
| `anthropic-api-key` | yes      | —                     | Anthropic API key                                                 |
| `github-token`      | no       | `${{ github.token }}` | PR 作成に使うトークン                                             |

## Outputs

| Name               | 説明                                                     |
| ------------------ | -------------------------------------------------------- |
| `result`           | `created`(PR 作成済み)または `skipped`(該当なし)         |
| `pr-url`           | 作成された PR の URL                                     |
| `pr-number`        | 作成された PR の番号                                     |
| `target-file`      | seed として選ばれた行が含まれるファイルパス              |
| `target-line`      | seed として選ばれた行番号                                |
| `branch`           | push された削除ブランチ名                                |
| `base-branch`      | 削除ブランチのベースブランチ名                           |
| `title`            | 生成された PR タイトル(`title-format` を展開した結果)    |
| `body-path`        | PR 本文が書き込まれたファイルのパス                      |
| `last-commit-date` | seed ファイルの最終 commit 日(`YYYY-MM-DD`)              |
| `age-days`         | seed ファイルの最終 commit からの経過日数                |

通知ステップを書くときは `if: steps.<id>.outputs.result == 'created'` を付けて、
候補が見つからなかった日はスキップするのがおすすめです。

## 仕組み

Action 内部では公式の [`anthropics/claude-code-action`](https://github.com/anthropics/claude-code-action) を呼び出し、
[`playbook.md`](playbook.md) に書かれた手順を Claude に実行させます。
Claude が削除ブランチを push したあと、Action 末尾の step が `gh pr create` で PR を作成します。
動作ロジックを変えたい場合は `playbook.md` を編集してください。

## 制限

- 1 回の実行で削除候補にするのは 1 行のみ
- ロックファイル・バイナリ・大きなファイル(>200KB)は除外
- 同じファイル内で 20 行連続で却下されたら、別ファイルに切り替え
- 全体で 5 ファイル分の試行で適切な行が見つからなければ skipped で終了
