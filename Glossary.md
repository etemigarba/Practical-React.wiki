# Glossary

**Batching** — React groups multiple state updates into one re-render. Why
`setCount(count + 1)` three times adds 1, and `setCount(c => c + 1)` three times adds 3.

**Client Component** — in a framework with RSC, a component marked `'use client'` that runs
in the browser and can hold state. Every component in this repo's Vite apps is effectively
one.

**Commit** — the phase where React applies the computed differences to the DOM and runs
effects. Follows render and reconciliation.

**Component** — a function returning JSX. PascalCase, or React treats the name as a DOM tag.

**Context** — a way to pass a value to any depth without threading props. Transports state;
does not manage it.

**Controlled component** — an input whose value comes from state and whose changes go through
`onChange`. The opposite is *uncontrolled*, where the DOM keeps the value.

**Custom hook** — a function starting with `use` that calls other hooks. Shares logic, not
markup. Each call site gets isolated state.

**Declarative** — describing the result rather than the steps. React's core idea.

**Dependency array** — the second argument to `useEffect`/`useMemo`/`useCallback`. `[]` means
"once"; `[a, b]` means "whenever a or b changes"; omitting it means "every render".

**Derived state** — a value computed from other state. Should be computed during render, not
stored and synced with an effect.

**Effect** — code that synchronises with something outside React. Cleanup runs before the
next effect and on unmount.

**Element** — the object `<Foo />` evaluates to. Cheap; a description, not a DOM node.

**Error boundary** — a class component that catches render-time errors below it and shows a
fallback. Does not catch handler or async errors.

**Fragment** — `<>…</>`. Groups siblings without adding a DOM node.

**Hook** — a function starting with `use` that plugs into React's state and lifecycle. Top
level only — never in a condition or loop.

**Hydration** — attaching React to server-rendered HTML. Relevant to frameworks, not to a
Vite SPA.

**JSX** — JavaScript syntax that compiles to `React.createElement` calls. Not HTML.

**Key** — the identity of a list item between renders. Stable and unique; not the index if
the list can reorder.

**Lifting state** — moving state up to the closest common ancestor of the components that
need it.

**Memoisation** — caching a value (`useMemo`), a function identity (`useCallback`), or a
render (`memo`). A tool, not a default.

**Mutation** — changing an object in place. Forbidden for state; copy instead.

**Optimistic update** — applying a change in the UI before the server confirms it, with a
rollback if it fails.

**Props** — inputs to a component. Read-only; they flow down.

**Prop drilling** — threading a prop through components that do not use it. Usually solved by
composition, sometimes by Context.

**Pure** — same input, same output, no side effects. Components must be pure during render.

**Query key** — the cache identity in TanStack Query. Same key, same cached result.

**Reconciliation** — comparing the new element tree with the previous one to work out the
minimum set of DOM changes.

**Reducer** — a pure `(state, action) => newState` function. Testable without React.

**Ref** — a mutable box that survives renders without causing one. For DOM nodes, timer ids,
and measurements.

**Render** — React calling your component to get elements. Not the same as touching the DOM.

**Server Component** — a component that runs on the server, can await data directly, and
ships no JavaScript. Needs a framework; see `docs/rsc-notes.md`.

**Server state** — data that lives on a server and is merely cached in the client. Belongs in
a query library, not `useState`.

**Snapshot** — the values a component sees during one render. `count` does not change until
the next render.

**StrictMode** — a development-only wrapper that double-invokes renders and effects to
surface impurity. No effect in production.

**Suspense** — a boundary that shows a fallback while something below it is loading.

**Transition** — an update marked as interruptible with `useTransition`, so urgent updates
(typing) are not blocked by expensive ones.

**Virtualization** — rendering only the rows currently visible. The single largest win for
long lists.
