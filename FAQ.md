# FAQ

### Do I need permission to use this in my own course?

No. MIT licence, and the author's explicit intent: adopt it, edit it, rename it, translate
it, charge for a course built on it. No email required. Attribution is welcome, not
required.

### Why Vite and not Create React App?

CRA is deprecated and slow. Vite is what new React projects use.

### Why JavaScript and not TypeScript?

The course teaches TypeScript as the *next* step. Adding it to lesson one would mean
debugging type errors while also learning what a component is. Add it after Part 3 — the
migration is a good exercise in itself.

### Do I need an API key?

No. Every app runs offline against a bundled mock API. Project 2 will use live TMDB data if
you supply a key, but nothing requires it.

### Why does my effect run twice?

StrictMode in development calls components and effects twice to surface impure code and
missing cleanup. It does not happen in production. Do not "fix" it by removing StrictMode —
fix the effect it is complaining about.

### Should I wrap everything in `memo`?

No. `memo` has its own cost, hides real bugs, and does nothing at all if the parent passes a
new object or function each render. Profile first. Part 3, lesson 19.

### Context or Redux?

For these projects, neither — most "global state" turns out to be server state, which belongs
in a query cache. What is left (theme, current user, favourites) fits in Context. Reach for a
store when you have genuinely global, frequently-changing client state and can name it.

### Why is there only one class component?

Error boundaries have no hook equivalent: `getDerivedStateFromError` and `componentDidCatch`
are class-only. Everything else in the repo is a function.

### Why is `useEffect` taught so late and so negatively?

Because most `useEffect` calls in real codebases should not exist. Deriving state,
transforming data and responding to clicks all have better homes. The lesson leads with the
exclusions on purpose.

### Can I use this repo's code in a commercial product?

Yes. That is what MIT permits and what the author intends.

### Something doesn't run.

See [Troubleshooting](Troubleshooting).
