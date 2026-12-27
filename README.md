# Config

<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
<a href="prettierrc.json"><img src="https://img.shields.io/badge/code_style-prettier-ff69b4.svg?logo=prettier&logoColor=white" alt="code style: prettier"></a>
<a href="tsconfig.json"><img src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white" alt="TypeScript: strict"></a>
<a href="https://github.com/drylikov/Config/actions/workflows/ci.yml"><img src="https://github.com/drylikov/Config/actions/workflows/ci.yml/badge.svg" alt="CI"></a>

> Shared TypeScript, ESLint, and Prettier configuration presets for clean, consistent JavaScript & TypeScript projects.

## What's Included

| File              | Purpose                                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------- |
| `.eslintrc.js`    | Main TypeScript ESLint configuration extending `@typescript-eslint` and `prettier`                            |
| `.eslintrc_js.js` | Base JavaScript ESLint rules reused by `.eslintrc.js`                                                         |
| `.eslintignore`   | Default ignore paths (`node_modules`, `dist`, `coverage`)                                                     |
| `prettierrc.json` | Prettier formatting rules (`semi: false`, `bracketSpacing: false`, `printWidth: 100`, `trailingComma: "es5"`) |
| `tsconfig.json`   | Strict TypeScript compiler preset targeting `ES2018` / `CommonJS`                                             |

## Installation

Install directly from GitHub:

```bash
npm install --save-dev github:drylikov/Config
```

## Usage

### ESLint

In your `.eslintrc.js`:

```javascript
module.exports = {
  extends: ["./node_modules/@drylikov/config/.eslintrc.js"],
}
```

### Prettier

In your `package.json`:

```json
{
  "prettier": "@drylikov/config/prettierrc.json"
}
```

### TypeScript

In your `tsconfig.json`:

```json
{
  "extends": "@drylikov/config/tsconfig.json"
}
```

## Scripts

Run checks inside this repository:

- `npm run prettier:check` — verify formatting with Prettier
- `npm run prettier:write` — auto-format Markdown, JSON, YAML, JS, and TS files
- `npm run eslint` — lint TypeScript files in `src/`
- `npm run tsc` — run TypeScript type-checking (`--noEmit`)
- `npm test` — run Prettier, ESLint, and TypeScript checks together

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
