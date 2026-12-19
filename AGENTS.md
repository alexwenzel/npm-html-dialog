# Agent guide

`html-dialog` is a tiny, dependency-free wrapper around the native `<dialog>` element. Setup, project layout,
commands and the release process are in the [Development section of the readme](readme.md#development); this file
only adds what an agent needs to keep in mind.

## Setup

- Node `>=22.19` (`.nvmrc` pins 22; `devEngines` in `package.json` makes npm refuse older versions).
- `npm ci`, then `npx playwright install chromium`: the tests run in a real headless Chromium.

## Before you open a pull request

Run `npm run check`. It runs everything CI runs, in the same order: lint (ESLint + Prettier), typecheck, tests with
coverage thresholds, build, size budgets, publint and arethetypeswrong. `npm run format` fixes formatting.

## Rules

- No runtime dependencies. The package must stay small: if a change makes the build bigger on purpose, raise the
  budget in `.size-limit.json` and update the table in the readme's Size section.
- Public API changes go into `src/types.ts`, the readme's API section and `CHANGELOG.md`.
- Every behaviour change needs a test in `test/`; the tests use the real DOM, so test what the user sees (markup,
  focus, `returnValue`, events) instead of internals.
- Don't bump `version`, tag or publish unless asked: releases follow the steps in the readme.
- Style: Prettier (4 spaces, no semicolons, single quotes, width 110), see `.prettierrc.json` and `.editorconfig`.
