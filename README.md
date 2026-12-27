# electron-webpack-react-typescript
This Electron boilerplate includes React and TypeScript chart examples. These
instructions cover `dev`. The default branch, `master`, has a different set of
chart components.

## Install

Run `yarn` or `npm install` in the repository root. The [package manifest](package.json)
targets Electron 1.x, webpack 3 and TypeScript 2.x. It also depends on `pg-native`
and a Git checkout of `agensgraph`. No Node.js version is specified; compatibility
with current toolchains is unverified.

## Development

1. Run `npm run build:main:dev` to prepare the Electron entry files in `dist/`.
2. Run `npm run start-renderer-dev`. The [webpack dev server](webpack.renderer.dev.config.js)
   starts Electron via `npm run start-main-dev` automatically.

Keep port `4567` available and leave `PORT` unset. The [main process](src/main/main.js)
always opens `http://localhost:4567/dist/app.html` in development, even if the
server uses a different port. If no window appears, check the terminal for
extension installation errors: window creation waits for both the React and
Redux DevTools installers to succeed.

## Production build limitation

`npm run build:main:prod` references `webpack.main.prod.config.js`, which is
missing on `dev`. This also stops `npm run build:prod` before its renderer step.
To build just the renderer, run `npm run build:renderer:prod`. Its
[configuration](webpack.renderer.prod.config.js) targets `dist/` and leaves
the Electron main process unbuilt.

## Tests

`npm test` runs Jest on `tests/comp/`. The [component sample](tests/comp/Sample.spec.tsx)
expects a counter and buttons, while [SecondPage](src/renderer/page/second.tsx)
renders charts. The [Spectron sample](tests/e2e/sample.spec.js) is outside Jest's
test selection and expects the window title `My App`; [app.html](src/renderer/app.html)
sets it to `Title`.
