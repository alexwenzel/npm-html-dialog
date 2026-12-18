# Changelog

## 0.1.3 - 2026-12-18

### Added

- `npm run check` runs everything CI runs, in the same order

### Docs

- Readme restructured: features first, then installation (npm, CDN as ES module, CDN as classic script, self-hosted), quick start and helpers for every setup, API, recipes, details per feature
- Development section rewritten: project layout, commands, size budget, release steps

## 0.1.2 - 2026-12-18

### Changed

- The ESM build is now fully minified (Vite left whitespace in `es` library output): 3702 B → 2931 B, brotli 1311 B → 1148 B
- IIFE build no longer carries the `Symbol.toStringTag` module marker
- Shorter error messages
- size-limit budgets tightened (1.25 kB) and a tree-shaken `createDialog` check added (0.86 kB)

### Docs

- Readme documents the size and why the package stays small

## 0.1.1 - 2026-12-18

### Fixed

- Type declarations now resolve under `moduleResolution: node16` / `nodenext` (relative imports in `.d.ts` carry `.js` extensions); previously all exports were typed `any` (#3)
- Build checks declarations under `nodenext`, CI runs `@arethetypeswrong/cli`

## 0.1.0 - unreleased

Rewrite in TypeScript. **Breaking**, see [MIGRATION.md](MIGRATION.md).

### Added

- `createDialog()` with promise-based `open()` that resolves with the dialog's return value
- `alert()`, `confirm()`, `prompt()` helpers
- Options `modal`, `closeOnEscape`, `closeOnBackdrop`, `destroyOnClose`, `role`, `onOpen`, `beforeClose`, `onClose`
- Button options `value`, `onClick`, `on` (any DOM event)
- `aria-labelledby` / `aria-describedby`, `role="alertdialog"` for `alert()` / `confirm()`
- TypeScript types, `exports` map, CDN builds (`html-dialog.iife.js`, `html-dialog.js`)
- Tests in real Chromium (Vitest + Playwright), CI and tag-based release workflow

### Changed

- License changed from GPL-3.0 to MIT

- Strings are rendered as text; HTML requires `html: true` (fixes an XSS risk)
- Submit buttons close the dialog natively; native form validation now works
- `classNames` are merged instead of replaced
- Dialog elements are held by reference instead of looked up in `document` (works in shadow roots)

### Removed

- `create()`, `getDialog()`, `getForm()` (use `element` / `form`), `this`-bound callbacks, `dist/` in the repository, Rollup / Babel tooling

## 0.0.10

Last release of the previous API.
