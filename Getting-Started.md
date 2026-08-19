# Getting Started

## 1 · Check your tools

```bash
node -v    # need v20.11.0 or later
npm -v     # need 10 or later
```

If Node is older, install version 22 from [nodejs.org](https://nodejs.org) or use `nvm`
(the repo has an `.nvmrc`, so `nvm use` is enough).

## 2 · Clone and install

```bash
git clone https://github.com/<your-account>/react-practically.git
cd react-practically
npm install
```

One install covers all six apps — they are npm workspaces. It takes a couple of minutes and
about 350 MB. After that you can work entirely offline.

## 3 · Run something

```bash
npm run part1        # → http://localhost:5173
```

| Command | App | Port |
|---|---|---|
| `npm run part1` | Part 1 examples | 5173 |
| `npm run part2` | Part 2 examples | 5174 |
| `npm run part3` | Part 3 examples | 5175 |
| `npm run todo` | Todo app | 5176 |
| `npm run movies` | Movie search | 5177 |
| `npm run dashboard` | Capstone dashboard | 5178 |

Each app uses its own port, so you can have several running at once.

## 4 · Install React DevTools

[Chrome](https://chromewebstore.google.com/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
· [Firefox](https://addons.mozilla.org/firefox/addon/react-devtools/)

Two new tabs appear in your browser's dev tools: **Components** (inspect the tree, props and
state) and **Profiler** (which components rendered, and how long they took). Part 3 assumes
you have the Profiler open.

## 5 · Your first ten minutes

1. Open `npm run part1` and click through all seven examples.
2. Open `src/part-1-beginner/src/examples/UseStateCounter.jsx` in an editor.
3. Change a number. Save. The browser updates without losing your place — that's Vite's hot
   module replacement.
4. Break something on purpose: delete a `key`, remove a closing tag, call `onClick={fn()}`.
   Read each error. Undo.

That loop — read, change, break, read the error — is the whole method.

## Other commands

```bash
npm test                  # every test suite
npm test -w todo-app      # one workspace
npm run lint
npm run build
npm run format
```

## Signing in to the capstone

Any name, password `react`. The authentication is simulated and verifies nothing.
