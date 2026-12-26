# @drylikov/config

> Shared TypeScript, ESLint, and Prettier configuration presets for clean, consistent JavaScript & TypeScript projects.

[[https://img.shields.io/badge/license-MIT-blue.svg]](./LICENSE)
[[https://img.shields.io/github/last-commit/drylikov/Config]](https://github.com/drylikov/Config/commits/drylikov)

## What's Included

| File | Purpose |
| --- | --- |
| `.eslintrc.js` | Main TypeScript ESLint configuration extending `@typescript-eslint` and `prettier` |
| `.eslintrc_js.js` | Base JavaScript ESLint rules reused by `.eslintrc.js` |
| `.eslintignore` | Default ignore paths (`node_modules`, `dist`, `coverage`) |
| `prettierrc.json` | Prettier formatting rules (`semi: false`, `bracketSpacing: false`, `printWidth: 100`, `trailingComma: "es5"`) |
| `tsconfig.json` | Strict TypeScript compiler preset targeting `ES2018` / `CommonJS` |

## Installation

Install directly from GitHub:

```bash
npm install --save-dev github:drylikov/Config
