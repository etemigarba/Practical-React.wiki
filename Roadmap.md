# Roadmap

Version 1.0.0 shipped in 2026 with the full three-part course. This page is a public
to-do list; nothing here is a commitment, and anyone is welcome to build any of it and open a
pull request.

## Under consideration

**A TypeScript track.** A parallel `src/typescript/` set of the same examples, so the course
can be taught either way. This is the most-requested addition on every React curriculum and
the closing slide already names it as the next step.

**A runnable RSC module.** A separate Next.js workspace rebuilding Project 2's search page
with Server Components, so `docs/rsc-notes.md` stops being the only non-runnable lesson. The
cost is a second framework in the install; the benefit is the one lesson that currently has
no code you can click.

**An accessibility part.** Keyboard traps, focus management on route change, ARIA for the
virtualized table, and testing with `@testing-library/jest-dom` accessibility matchers. The
existing examples are keyboard-usable but the topic is never taught directly.

**Playwright end-to-end tests.** One flow per project, to complement the RTL suites and to
demonstrate the layer the testing slide mentions but does not show.

**Localised copy.** The examples already use neutral data; the docs could carry translations.
Contributions in any language are welcome.

## Smaller items

- A `useToggle` / `useMediaQuery` addition to `src/shared/`
- Column sorting on the capstone's virtualized table, preserving scroll position
- A bundle-analysis walkthrough with `vite-bundle-visualizer`
- A worked "migrate this class component to hooks" exercise for students arriving from older
  codebases
- Web Vitals instrumentation in the capstone, so lesson 24's last item has code

## Deliberately out of scope

- **A state management library.** Context plus a query library covers these projects. Adding
  Redux would teach the tool, not the problem.
- **A CSS framework.** One styling opinion is enough, and it should not compete with React
  for the student's attention.
- **A real backend.** Every mock API in this repo is honest about being a mock. A real server
  would double the setup cost and halve the number of people who finish Part 1.
- **Video.** This is a repository and a slide deck. Anyone is free to record their own.

## Versioning

The version number tracks the *course*, not the libraries it teaches:

- **Patch** — corrections, clarifications, dependency bumps
- **Minor** — a new lesson, exercise or document
- **Major** — a restructure of the three-part shape

See `CHANGELOG.md`.
