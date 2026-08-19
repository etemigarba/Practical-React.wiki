# Curriculum

26 lessons, 3 exercises, 3 projects. Written docs live in `docs/`; runnable code lives in
`src/`.

## Part 1 — Absolute beginners

| # | Lesson | Code |
|---|---|---|
| 1 | What React actually does | `DeclarativeVsImperative.jsx` |
| 2 | Project setup with Vite | `part-1-beginner/README.md` |
| 3 | JSX in six rules | `JsxRules.jsx` |
| 4 | Components & props | `ComponentsAndProps.jsx` |
| 5 | Rendering lists & keys | `ListsAndKeys.jsx` |
| 6 | Events & conditional rendering | `EventsAndConditionals.jsx` |
| 7 | useState | `UseStateCounter.jsx` |
| 8 | Controlled inputs | `ControlledForm.jsx` |

**Exercise:** StarRating · **Project:** Todo app

## Part 2 — Intermediate

| # | Lesson | Code |
|---|---|---|
| 9 | useEffect — when, and when not | `EffectTimer.jsx` |
| 10 | Fetching data safely | `FetchWithAbort.jsx` |
| 11 | Lifting state & composition | `LiftingState.jsx` |
| 12 | useContext | `ThemeContext.jsx` |
| 13 | useReducer | `TodoReducer.jsx` |
| 14 | Custom hooks | `CustomHooks.jsx` |
| 15 | React Router | `RouterDemo.jsx` |
| 16 | TanStack Query | `QueryDemo.jsx` |
| 17 | Styling: pick one | `shared/theme.css` |

**Exercise:** UseFetchOnce (four bugs) · **Project:** Movie search

## Part 3 — Advanced

| # | Lesson | Code |
|---|---|---|
| 18 | How a render actually works | `RenderPipeline.jsx` |
| 19 | memo, useMemo, useCallback | `MemoDemo.jsx` |
| 20 | Refs & escape hatches | `RefsDemo.jsx` |
| 21 | Suspense & lazy loading | `SuspenseLazy.jsx` |
| 22 | Error boundaries | `ErrorBoundaryDemo.jsx` |
| 23 | Concurrent UI | `ConcurrentDemo.jsx` |
| 24 | Performance checklist | `VirtualizedList.jsx` |
| 25 | Testing what matters | `__tests__/` folders |
| 26 | Architecture | the repo layout |

**Also:** Server Components (`docs/rsc-notes.md`, documented not runnable)
**Exercise:** SlowList · **Project:** Analytics dashboard (capstone)

## What is deliberately not here

- **TypeScript** — the course's own closing slide names it as the next step
- **Redux / Zustand** — Context plus a query library covers everything these projects need
- **Server-side rendering beyond the RSC notes** — needs a framework, out of scope
- **CSS frameworks** — one styling opinion is enough, and it should not be React's
