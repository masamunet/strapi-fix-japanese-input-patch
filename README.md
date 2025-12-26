# Strapi Content Manager Patch for Japanese Input

Fixes the issue where pressing Enter during Japanese IME composition in the Strapi Content Manager (Blocks editor) causes a newline insertion instead of just confirming the composition.

This patch addresses the `isComposing` event handling issue in the slate-based editor component.

## Usage

This patch is designed to be used with [patch-package](https://www.npmjs.com/package/patch-package).

1.  Install `patch-package` if you haven't already.
    - npm: `npm i -D patch-package`
    - pnpm: `pnpm add -D patch-package`
    - yarn: `yarn add -D patch-package`
2.  Ensure `postinstall` runs `patch-package`:
    - `package.json` example:
      ```json
      {
        "scripts": {
          "postinstall": "patch-package"
        }
      }
      ```
3.  Copy the patch file into your `patches/` directory (create it if it doesn't exist):
    - `patches/@strapi+content-manager+5.31.0.patch`
4.  Reinstall dependencies (or run `npx patch-package`) to apply.

## Verification

1.  Start Strapi and open the Content Manager.
2.  Create or edit a content type entry with a Blocks editor field.
3.  Switch the IME to Japanese, type a word, and press Enter to confirm the composition.
4.  Confirm that no newline is inserted and the composition is committed as expected.

## Compatibility

-   Tested with Strapi v5.31.0
-   File: `@strapi+content-manager+5.31.0.patch`

## License

MIT
