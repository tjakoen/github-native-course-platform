---
id: 002-split-console-app
status: todo
track: cleanup
depends: []
touches: [console/site]
owner: human
---

# Split console/site/app.mjs by view

app.mjs is about 2,000 lines and holds every view and action of the Course Console. The audit of
2026-12-29 asked for a split by view.

## Proposal

The console is a no-build ES module site, so this is moving code into new modules under
`console/site/lib/` or a new `console/site/views/`, one view per commit: settings, overview,
students, grading review, attendance, prompts. app.mjs keeps boot, routing and shared state.

## Done when

The lint, intent goldens, grading regressions and `npm run test:demo` pass after each commit.

## Your call

Whether to do it, and when. The sunset plan (001-sunset) may make it not worth the diff.

- [ ] Decide
- [ ] Move one view per commit
