# html-dialog

[![CI](https://github.com/alexwenzel/npm-html-dialog/actions/workflows/ci.yml/badge.svg)](https://github.com/alexwenzel/npm-html-dialog/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/html-dialog)](https://www.npmjs.com/package/html-dialog)

A tiny, dependency-free, promise-based wrapper around the native
[`<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog) element.
Written in TypeScript, works with any framework or none.

- **Tiny**: 1.15 kB min+brotli for everything, 0.86 kB if you only import `createDialog`. No dependencies. See [Size](#size).
- **Native**: focus trapping, <kbd>Esc</kbd>, backdrop and top layer come from the browser. See [Browser support](#browser-support).
- **Promise-based**: `const choice = await dialog.open()`.
- **Accessible**: the dialog is labelled by its title and described by its content; `alert()` and `confirm()` use `role="alertdialog"`. See [Accessibility](#accessibility).
- **Styleable**: you bring the CSS, there is none shipped. See [Styling](#styling).

<p>
  <img src="docs/images/alert.png" width="240" alt="alert() dialog">
  <img src="docs/images/confirm.png" width="240" alt="confirm() dialog">
  <img src="docs/images/prompt.png" width="240" alt="prompt() dialog">
  <img src="docs/images/styled.png" width="240" alt="Custom styled dialog">
</p>

> Upgrading from 0.0.x? See [MIGRATION.md](MIGRATION.md).

## Installation

**npm**, for projects with a bundler (Vite, webpack, esbuild, …):

```sh
npm i html-dialog
```

**CDN as an ES module**, no build step. [jsDelivr](https://www.jsdelivr.com) is shown, [unpkg](https://unpkg.com) works the same way:

```html
<script type="module">
    import { createDialog } from 'https://cdn.jsdelivr.net/npm/html-dialog@0.1/dist/html-dialog.js'
</script>
```

**CDN as a classic script**, no build step and no `type="module"`. Everything is available on the global `HtmlDialog`:

```html
<script src="https://cdn.jsdelivr.net/npm/html-dialog@0.1/dist/html-dialog.iife.js"></script>
```

**Self-hosted**: download `html-dialog.js` (ES module) or `html-dialog.iife.js` (classic script) from the
[GitHub release](https://github.com/alexwenzel/npm-html-dialog/releases), serve it yourself and use the same snippets
as above with your own path:

```html
<script type="module">
    import { createDialog } from '/assets/html-dialog.js'
</script>
```

## Quick start

Everything is available in every setup, only the way you get hold of the functions differs:

```js
// npm, ES module from a CDN, self-hosted ES module
import { createDialog, alert, confirm, prompt } from 'html-dialog' // or the CDN / self-hosted URL

// classic script
const { createDialog, alert, confirm, prompt } = HtmlDialog
```

The rest is the same everywhere:

```js
const dialog = createDialog({
    title: 'Delete item?',
    content: 'This cannot be undone.',
    buttons: [
        { text: 'Cancel', value: 'cancel' },
        { text: 'Delete', value: 'delete', autofocus: true },
    ],
})

const choice = await dialog.open() // 'cancel' | 'delete' | '' (Escape)
```

Top-level `await` needs an ES module. In a classic script use `.then()` or wrap it in an `async` function:

```js
dialog.open().then((choice) => console.log(choice))
```

The dialog is created immediately but only added to the DOM on the first `open()`.
Buttons are submit buttons of a `<form method="dialog">` by default, so clicking one closes the dialog and its
`value` becomes the result.

## Helpers

Drop-in replacements for the browser's `alert`, `confirm` and `prompt`. They are part of every build, remove themselves
from the DOM afterwards and accept the same options as `createDialog` (except `content` and `buttons`), plus `okText` and
`cancelText`. With a bundler they are tree-shakeable, so you only pay for the ones you import.

```js
import { alert, confirm, prompt } from 'html-dialog' // classic script: HtmlDialog.alert(…)

await alert('Saved.')

if (await confirm('Delete this item?', { okText: 'Delete' })) {
    // ...
}

const name = await prompt('Your name?', {
    defaultValue: 'Ada',
    inputAttributes: { required: '', autocomplete: 'name' },
}) // string, or null if cancelled
```

In a classic script, without `await`:

```js
HtmlDialog.confirm('Delete this item?').then((ok) => console.log(ok))
```

| helper                       | resolves                                                    |
| ---------------------------- | ----------------------------------------------------------- |
| `alert(message, options?)`   | `void` when dismissed                                       |
| `confirm(message, options?)` | `true` for OK, `false` for Cancel, <kbd>Esc</kbd>, backdrop |
| `prompt(message, options?)`  | the entered `string`, or `null` if cancelled                |

`prompt` additionally takes `defaultValue` and `inputAttributes` (attributes set on the `<input>`).

## API

### `createDialog(options): DialogInstance`

| option            | type                                       | default         | description                                                                                  |
| ----------------- | ------------------------------------------ | --------------- | -------------------------------------------------------------------------------------------- |
| `content`         | `string \| Node`                           | **required**    | Dialog body. Strings are inserted as text.                                                   |
| `title`           | `string \| Node`                           | -               | Title, also used as the accessible name.                                                     |
| `html`            | `boolean`                                  | `false`         | Insert string `title` / `content` as HTML. Only for trusted input.                           |
| `buttons`         | `ButtonOptions[]`                          | `[]`            | See below.                                                                                   |
| `role`            | `'dialog' \| 'alertdialog'`                | `'dialog'`      | Use `alertdialog` for messages that demand a response.                                       |
| `modal`           | `boolean`                                  | `true`          | `showModal()` vs. `show()`.                                                                  |
| `closeOnEscape`   | `boolean`                                  | `true`          | Allow closing with <kbd>Esc</kbd>.                                                           |
| `closeOnBackdrop` | `boolean`                                  | `false`         | Close when the backdrop is clicked.                                                          |
| `destroyOnClose`  | `boolean`                                  | `false`         | Remove the dialog from the DOM after closing.                                                |
| `appendTo`        | `Element`                                  | `document.body` | Where to insert the dialog on first open. Shadow roots work.                                 |
| `classNames`      | `{ dialog, title, content, buttons }`      | -               | CSS classes per part (all optional).                                                         |
| `onOpen`          | `(dialog) => void`                         | -               | Called after opening.                                                                        |
| `beforeClose`     | `(returnValue, dialog) => boolean \| void` | -               | Called before closing (button, <kbd>Esc</kbd>, backdrop, `close()`). Return `false` to veto. |
| `onClose`         | `(returnValue, dialog) => void`            | -               | Called after closing.                                                                        |

### `ButtonOptions`

| option      | type                                       | default      | description                                                       |
| ----------- | ------------------------------------------ | ------------ | ----------------------------------------------------------------- |
| `text`      | `string`                                   | **required** | Button label.                                                     |
| `value`     | `string`                                   | `''`         | Becomes the dialog's return value.                                |
| `type`      | `'submit' \| 'button' \| 'reset'`          | `'submit'`   | `submit` closes the dialog and runs form validation.              |
| `autofocus` | `boolean`                                  | `false`      | Focus this button on open.                                        |
| `className` | `string`                                   | -            | CSS classes.                                                      |
| `onClick`   | `(event, dialog) => void`                  | -            | Click handler. `event.preventDefault()` keeps the dialog open.    |
| `on`        | `{ [eventName]: (event, dialog) => void }` | -            | Handlers for any other DOM event, e.g. `{ mouseenter, keydown }`. |

### `DialogInstance`

| member                    | description                                                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `open(): Promise<string>` | Opens the dialog. Resolves with the return value when it closes. Calling it while open returns the same promise. |
| `close(returnValue?)`     | Closes the dialog (respects `beforeClose`).                                                                      |
| `destroy()`               | Closes if needed, removes the element and detaches all listeners. Further `open()` / `close()` throw.            |
| `element`                 | The `HTMLDialogElement`.                                                                                         |
| `form`                    | The inner `HTMLFormElement`.                                                                                     |
| `isOpen`                  | `true` while open.                                                                                               |

### Generated markup

```html
<dialog class="…" aria-labelledby="html-dialog-1-title" aria-describedby="html-dialog-1-content">
    <form method="dialog">
        <div id="html-dialog-1-title" class="…">Title</div>
        <div id="html-dialog-1-content" class="…">Content</div>
        <div class="…">
            <button type="submit" value="ok" class="…">OK</button>
        </div>
    </form>
</dialog>
```

## Recipes

### Form with validation

Submit buttons use the browser's built-in validation, so a `required` input blocks closing until it is filled.

```js
const input = Object.assign(document.createElement('input'), { name: 'email', type: 'email', required: true })
const label = document.createElement('label')
label.append('Email: ', input)

const dialog = createDialog({
    title: 'Subscribe',
    content: label,
    destroyOnClose: true,
    buttons: [
        { text: 'Cancel', type: 'button', onClick: (_, d) => d.close('cancel') },
        { text: 'Subscribe', value: 'ok' },
    ],
})

if ((await dialog.open()) === 'ok') subscribe(input.value)
```

Keep cancel as `type: 'button'`: the first submit button is the one <kbd>Enter</kbd> triggers, and cancelling should skip validation.

### Prevent accidental closing

```js
createDialog({
    content: 'You have unsaved changes.',
    beforeClose: (value) => value === 'discard' || confirmedElsewhere(),
    buttons: [{ text: 'Discard', value: 'discard' }],
}).open()
```

### Styling

No CSS is included. Use `classNames` and the native `::backdrop`:

```css
.my-dialog {
    border: 0;
    border-radius: 0.75rem;
    padding: 1.5rem;
}
.my-dialog::backdrop {
    background: rgb(0 0 0 / 0.5);
}
```

```js
createDialog({ content: 'Hi', classNames: { dialog: 'my-dialog' } })
```

### Non-modal

`modal: false` uses `show()`: no backdrop, no focus trap, the page stays interactive.

See [demo/index.html](demo/index.html) for a runnable page (`npm run dev`).

## Size

| File                      | Minified | gzip   | brotli  |
| ------------------------- | -------- | ------ | ------- |
| `html-dialog.js` (ESM)    | 2.9 kB   | 1.3 kB | 1.15 kB |
| `html-dialog.iife.js`     | 2.9 kB   | 1.3 kB | 1.14 kB |
| `import { createDialog }` | -        | -      | 0.86 kB |

What keeps it small:

- The browser does the work. Focus trap, <kbd>Esc</kbd>, backdrop and top layer come from `<dialog>`, so none of that code ships.
- No runtime dependencies and no bundled CSS.
- Both the ESM and the IIFE build are fully minified, with no polyfills or transpiled helpers (target ES2020).
- `sideEffects: false` and ES modules, so bundlers drop what you don't import, e.g. `alert`, `confirm` and `prompt`.
- The size is checked in CI with [size-limit](https://github.com/ai/size-limit); a growing build fails the pipeline.

What you get: fewer bytes to download and parse, nothing to audit or update besides this package, and it works straight from a CDN without a build step.

## Browser support

All browsers with `HTMLDialogElement` (Chrome/Edge 37+, Firefox 98+, Safari 15.4+). `beforeClose` on <kbd>Esc</kbd> relies on the `cancel` event; some browsers may close on a repeated <kbd>Esc</kbd> regardless.

## Accessibility

- The dialog is named by its title (`aria-labelledby`) and described by its content (`aria-describedby`). Give every dialog a `title`.
- `alert()` and `confirm()` use `role="alertdialog"`. Set `role` yourself for custom alerts.
- Modal dialogs trap focus, close with <kbd>Esc</kbd> and return focus to the previously focused element natively.
- Use `autofocus` on the safest or most expected action; for destructive confirmations avoid focusing the destructive button.
- Style focus indicators and respect `prefers-reduced-motion` in your own CSS.

## Security

`title` and `content` strings are inserted with `textContent`. Pass DOM nodes for rich content, or opt into `html: true` only with trusted or sanitized markup.

## Development

Node 22.19 or newer (`.nvmrc` pins 22, `devEngines` in `package.json` enforces the minimum). The tests run in a
real Chromium via Playwright. Agents: see [AGENTS.md](AGENTS.md).

```sh
npm ci
npx playwright install chromium
npm run dev
```

| path              | what                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------- |
| `src/`            | The library: `dialog.ts` (`createDialog`), `helpers.ts` (`alert`, `confirm`, `prompt`)    |
| `test/`           | Vitest browser tests, coverage thresholds are enforced                                    |
| `demo/index.html` | Runnable page that imports straight from `src/`; `npm run dev` serves it with live reload |

| command             | what                                                                            |
| ------------------- | ------------------------------------------------------------------------------- |
| `npm run dev`       | Serve the demo                                                                  |
| `npm test`          | Run the tests once, with coverage (`npm run test:watch` to keep them running)   |
| `npm run lint`      | ESLint and a Prettier check (`npm run format` fixes formatting)                 |
| `npm run typecheck` | `tsc` without emitting                                                          |
| `npm run build`     | Build `dist/` (ESM, IIFE and type declarations)                                 |
| `npm run size`      | Check the built files against the budgets in `.size-limit.json` (needs a build) |
| `npm run check`     | Everything CI runs, in the same order. Run this before opening a pull request.  |

If a change makes the build bigger and you accept that, raise the budget in `.size-limit.json` and update the table in [Size](#size).

### Release

1. In the pull request: bump `version` in `package.json` and add the version to [CHANGELOG.md](CHANGELOG.md).
2. Merge it.
3. Tag the merge commit on `main` and push the tag: `git tag v0.1.3 && git push origin v0.1.3`.

CI then runs all checks, publishes to npm (trusted publishing with provenance) and creates the GitHub release with
`html-dialog.js` and `html-dialog.iife.js` attached. Changes that only touch documentation don't need a release;
npmjs.com shows the new readme with the next one.

## License

[MIT](LICENSE)
