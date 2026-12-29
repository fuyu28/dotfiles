# Editor profiles

## VS Code

設定、ショートカット、プロファイル、拡張機能は Settings Sync で配る。このリポジトリからは配置しない。

Settings Sync では削除も同期されるので、履歴用のコピーを private リポジトリの
`dotfiles-private/vscode/data/` に残す。設定を変えたら次を実行し、差分を確認してコミットする。

```sh
mise run vscode-backup
```

`private = true` の端末でだけ使える。

## Cursor

プロファイルは、言語名を付けた `.code-profile` ファイルとしてこのディレクトリで管理する。

1. `Preferences: Open Profiles (UI)` を開き、対象のメニューから **Export Profile** を選ぶ。
2. このディレクトリに小文字の言語名で保存する（例: `go.code-profile`）。
3. トークン・ローカルパス・社内URLが含まれないことを確認してからコミットする。

復元するときは、同じ画面の **Import Profile** で対応するファイルを読み込む。
