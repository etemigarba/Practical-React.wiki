# Troubleshooting

## Install and start-up

**`npm install` fails with an engine error**
Node is too old. Need ≥ 20.11; install 22.

**`npm error Unsupported URL Type "workspace:"`**
npm is too old. Need ≥ 10 (`npm install -g npm@latest`).

**`EADDRINUSE: port 5173 already in use`**
Another Vite app is running. Stop it, or run a different part — each app has its own port
(5173–5178).

**Install seems to hang**
It is fetching ~350 MB. Give it a few minutes. If it genuinely stalls, delete `node_modules`
and any `package-lock.json`, then retry.

**`Failed to resolve import "@shared/…"`**
That alias is defined in each app's `vite.config.js` and points outside the app folder. It
works when you run through the workspace scripts (`npm run part1`) from the repository root.
Running `vite` from inside a copied-out folder without the alias will not work.

## While developing

**Blank white page**
Open the browser console — a render-time error blanks the tree. Nine times out of ten it is
`Objects are not valid as a React child` (you rendered an object instead of a field).

**"Rendered more hooks than during the previous render"**
A hook is inside an `if`, a loop, or after an early `return`. Move every hook to the top
level of the component.

**"Too many re-renders"**
You called a setter during render — usually `onClick={setOpen(true)}` instead of
`onClick={() => setOpen(true)}`.

**My input won't let me type**
It has a `value` but no `onChange`. React is holding it at the state value.

**Nothing updates when I change state**
You mutated it. `items.push(x)` and `user.name = 'x'` do not schedule a render. Copy first:
`[...items, x]`, `{ ...user, name: 'x' }`.

**Infinite loop in an effect**
A dependency is a new object or array each render. Memoise it, move it out of the component,
or depend on a primitive instead.

**Stale data after typing quickly**
No abort. A slow earlier request resolved after a fast later one. Part 2, lesson 10.

**The virtualized table shows nothing**
The scroll container needs a fixed height. `height: 420px`, not `height: 100%` inside a
parent with no height.

## Tests

**`ReferenceError: ResizeObserver is not defined`**
jsdom has no ResizeObserver. The capstone's `vitest.setup.js` stubs it — copy that block into
your own project.

**Virtualized rows are missing in a test**
jsdom has no layout engine, so every element reports a size of zero and the virtualizer
concludes that no rows fit. The capstone's `vitest.setup.js` stubs `offsetWidth`,
`offsetHeight` and `getBoundingClientRect` — note that TanStack Virtual reads
`offsetHeight`, so stubbing only `getBoundingClientRect` will not fix it.

**`waitFor` times out on a query test**
The mock API waits 300–700 ms on purpose. Raise the timeout rather than shortening the
latency — the latency is what makes the loading states testable.

**An MSW test fails with "unhandled request"**
By design: the setup uses `onUnhandledRequest: 'error'` so an unexpected network call is a
test failure rather than a silent pass. Add a handler, or check why the code is calling out.

## Still stuck?

Open an issue with the app name, the command you ran, your Node version, and the full error.
