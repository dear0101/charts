# AGENTS.md

## Cursor Cloud specific instructions

This is a Vue 2 data visualization dashboard ("my-charts") — a purely frontend SPA with no backend or database.

### Node version requirement
This project uses `node-sass@4.14.1` which requires **Node.js 14**. Node 16+ will fail to compile `node-sass` due to Python/node-gyp incompatibilities. The environment is configured with `nvm` defaulting to Node 14.

### Key commands
All standard commands are in `package.json`:
- `npm run serve` — dev server on `http://localhost:8080/`
- `npm run build` — production build to `dist/`
- `npm run lint` — ESLint with auto-fix

### Gotchas
- `npm run lint` auto-fixes files in place. Run `git checkout -- .` afterward if you don't want lint auto-fixes committed.
- `lintOnSave` is set to `false` in `vue.config.js`, so the dev server does not lint on save.
- The original `package-lock.json` referenced the taobao npm mirror (expired cert). A fresh lockfile was generated pointing to the official npm registry.
- `README.md` has an unresolved git merge conflict — this is pre-existing in the repo.
- There are no automated tests in this project (no test framework or test files).
