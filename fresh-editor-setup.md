# Fresh Editor 設定メモ

## 他の環境へ持っていく方法

基本は以下で再現できます。

1. `~/.config/fresh/config.json` をコピー
2. 必要なコマンドをインストール
3. Fresh を再起動

## コピーするファイル

- `~/.config/fresh/config.json`

完全に同じ見た目・拡張も含めて移したい場合は、必要に応じて以下もまとめてコピーします。

- `~/.config/fresh/`

## この設定で前提になるコマンド

以下が PATH に入っている必要があります。

- `fresh`
- `prettier`
- `tsserver`
- `typescript-language-server`
- `vscode-json-language-server`
- `vscode-eslint-language-server`

## npm で入れる例

```bash
npm i -g prettier typescript typescript-language-server vscode-langservers-extracted
```

`vscode-langservers-extracted` に以下が含まれます。

- `vscode-json-language-server`
- `vscode-eslint-language-server`

## 有効にしている設定

- JSON / JSONC / JavaScript / TypeScript の LSP 自動開始
- JSON / JSONC / JavaScript / TypeScript の保存時 Prettier
- 自動補完ポップアップ
- Inline Diagnostics
- 保存時の末尾空白削除
- 保存時の最終改行追加

## 確認コマンド

```bash
fresh --cmd config show
```

個別確認例:

```bash
fresh --cmd config show | jq '.editor'
fresh --cmd config show | jq '.lsp'
fresh --cmd config show | jq '.languages'
```

## 反映確認ポイント

以下が `true` なら今回の目的に合っています。

- `editor.completion_popup_auto_show`
- `editor.diagnostics_inline_text`
- `editor.trim_trailing_whitespace_on_save`
- `editor.ensure_final_newline_on_save`
- `languages.json.format_on_save`
- `languages.jsonc.format_on_save`
- `languages.javascript.format_on_save`
- `languages.typescript.format_on_save`
- `lsp.json[0].auto_start`
- `lsp.jsonc[0].auto_start`
- `lsp.javascript[0].auto_start`
- `lsp.typescript[0].auto_start`

## 注意

- Fresh のバージョン差で設定名が変わる可能性があります
- ESLint の診断を本格利用する場合は、プロジェクト側に `eslint` 設定が必要なことがあります
- `config.json` だけコピーしても、必要コマンドが未インストールだと動きません
