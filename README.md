# Strapi Content Manager Patch for Japanese Input / 日本語入力修正パッチ

日本語 IME 変換中に Enter を押したとき、Strapi Content Manager（Blocks editor）で改行が入ってしまう問題を修正します。
このパッチは、slate ベースのエディタ内の `isComposing` イベント処理を調整します。

Fixes the issue where pressing Enter during Japanese IME composition in the Strapi Content Manager (Blocks editor) inserts a newline instead of confirming composition.
This patch adjusts `isComposing` event handling in the slate-based editor component.

## Usage / 使い方

このパッチは [patch-package](https://www.npmjs.com/package/patch-package) を使って適用します。
This patch is designed to be used with [patch-package](https://www.npmjs.com/package/patch-package).

1. `patch-package` をインストールします（未導入の場合）。/ Install `patch-package` if needed.
   - npm: `npm i -D patch-package`
   - pnpm: `pnpm add -D patch-package`
   - yarn: `yarn add -D patch-package`
2. `postinstall` で `patch-package` を実行するようにします。/ Ensure `postinstall` runs `patch-package`.
   - `package.json` example:
     ```json
     {
       "scripts": {
         "postinstall": "patch-package"
       }
     }
     ```
3. パッチファイルを `patches/` に配置します（なければ作成）。/ Copy the patch file into `patches/`.
   - `patches/@strapi+content-manager+5.31.0.patch`
4. 依存関係を再インストール（または `npx patch-package` を実行）して適用します。/ Reinstall dependencies (or run `npx patch-package`) to apply.

## Verification / 動作確認

1. Strapi を起動して Content Manager を開きます。/ Start Strapi and open Content Manager.
2. Blocks editor のあるコンテンツを作成または編集します。/ Create or edit an entry with a Blocks editor field.
3. IME を日本語にして文字を入力し、Enter で変換確定します。/ Switch IME to Japanese, type, and press Enter to confirm composition.
4. 改行が入らず、変換が確定されることを確認します。/ Confirm no newline is inserted and composition is committed.

## Compatibility / 対応バージョン

- Tested with Strapi v5.31.0
- File: `@strapi+content-manager+5.31.0.patch`

## License / ライセンス

MIT
