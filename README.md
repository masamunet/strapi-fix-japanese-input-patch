# Strapi Content Manager Patch for Japanese Input

Fixes the issue where pressing Enter during Japanese IME composition in the Strapi Content Manager (Blocks editor) causes a newline insertion instead of just confirming the composition.

This patch addresses the `isComposing` event handling issue in the slate-based editor component.

## Usage

This patch is designed to be used with [patch-package](https://www.npmjs.com/package/patch-package).

1.  Copy the patch file to your `patches/` directory (or wherever you keep your patches).
2.  Ensure you have `patch-package` installed and configured in your `postinstall` script.

## Compatibility

-   Tested with Strapi v5.31.0
-   File: `@strapi+content-manager+5.31.0.patch`

## License

MIT
