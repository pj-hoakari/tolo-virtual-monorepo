# tolo-virtual-monorepo

TOLO の各リポジトリを 1 つのディレクトリの下に並べて扱うための、クローンと更新のタスクを置くリポジトリ  
クローンしたリポジトリはそれぞれ独立した git リポジトリのままで、このリポジトリの管理には含めない

## セットアップ

[mise](https://mise.jdx.dev) で `task` と `gh` を入れ、GitHub にログインする  
private のリポジトリは、ログインしていないとクローンできない

```bash
mise trust
mise install
gh auth login
```

## 使い方

```bash
task clone:core      # PoC 以外のすべて
task clone:backend   # バックエンドのサービスとライブラリ
task clone:web       # Web フロントエンド
task clone:mobile    # スタッフ用モバイルアプリ
task clone:infra     # 結合環境、配備、CI
task clone:poc       # PoC と実験
task clone:tolo-web  # リポジトリを 1 つだけ
```

クローン済みのリポジトリは飛ばす。タスクの一覧は `task --list` で表示する

```bash
task pull  # クローン済みのすべてのリポジトリを更新する
task mise  # mise の設定があるすべてのリポジトリで mise trust と mise install を実行する
```

どちらのタスクも、失敗したリポジトリがあっても残りを続け、最後に失敗したリポジトリの名前を表示する

各リポジトリの役割は [.agents/skills/virtual-monorepo/SKILL.md](.agents/skills/virtual-monorepo/SKILL.md) の表にある
