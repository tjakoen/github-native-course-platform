# GitHub-Native Course Platform - project guide

What this project is, how it is organized, and the rules for changing it without
breaking the design. This is the guidance an AI assistant (or a new contributor)
should read first. The full documentation lives in [docs/](docs/); deeper design
lives in [docs/architecture.md](docs/architecture.md) and the design notes
([docs/design/](docs/design/)).

## What it is

A university coursework, quiz, and grading platform that runs entirely on GitHub
Actions. The instructor drives everything from an Actions tab; students live in
their own repo; grades are delivered to an LMS (Canvas is the reference integration)
by a push workflow, with a CSV export as the fallback. Nothing is hosted.

## Repository layout

This is the umbrella / overview repo and the home of the **Course Console**. The
template code lives in two template repos, included here as **submodules**; the
console is a tracked directory:

| Path | Repo | What it is |
| --- | --- | --- |
| `teacher-template/` | teacher control center | The engine: `tools/` (Node), `.github/workflows/`, `grader/`, and `course.config.json`. |
| `student-template/` | student workspace | The per-student skeleton: content/quizzes/grades zones plus the student's own notes/journal/project. |
| `console/` | (this repo; formerly the standalone grader-ui) | The Course Console: a data-free Pages shell (deployed by `.github/workflows/pages.yml` to tjakoen.github.io/github-native-course-platform) for grading review, the attendance QR scanner, and intent-prompt generation. Has its own `console/CLAUDE.md` - read it before touching `console/`. `console/classes/`, `console/out/`, and `console/grader.config.json` are gitignored live-instance data (PII) - never commit them. |

To update a submodule: edit inside its folder, commit + push there, then from the
umbrella root `git add <folder>` and commit to move the pin.

## How grading works

Grading and publishing are **separate on purpose**:

- **Grade sweep** clones each submission at its snapshot commit, grades against
  the canonical tests in `grader/`, and writes the gradebook (`grades.csv`,
  `GRADEBOOK.md`) plus AI feedback notes. **Teacher-side only - never writes to
  student repos.**
- **Publish** is the only step that writes to student repos, and only for
  activities explicitly flagged for release. Dry-run by default.

The sweep is incremental and idempotent (keyed on the submission commit SHA), so
it can run as often as wanted and only does new work.

## Core invariant (do not break this)

**The engine is identical across all teacher repos; only the `grader/` tests and
each repo's `course.config.json` differ.** So:

- Shared tools (`tools/*.mjs`) stay **byte-identical** across teacher repos - edit once, copy to all.
- Nothing class-specific is hardcoded: orgs, section, workspace prefix, template
  owner, and Canvas settings come from `course.config.json` or workflow env.
- Everything that mutates repos defaults to a **dry run** and acts only on an
  explicit `execute` / `publish=true`.

## Access model

The **org owns every repo** so the engine can grade it and deliver results;
within that, **each student is the admin of their own repos** and no one else's.
Only teachers are org owners or hold admin on the infrastructure repos (teacher
control center, `*-solution`, templates, demos). `tools/org-audit.mjs` audits
this (rogue org owners, non-teacher access on infra repos, a student repo shared
with a second account, a workspace no student can see, and a permissive org base
permission). Its signals are collaborator-based, not name-based, because repo
name handles and `student.json` rarely equal the real GitHub login. Fixes stay
manual (demoting an org owner needs the `admin:org` scope).

## Conventions (hard rules)

- **Gitmoji** commit subject prefixes.
- **No em dashes** in prose or generated content.
- **No AI co-author trailers in commits.** AI involvement is disclosed openly in
  the README badge + footer instead, not in git trailers.
- **No student PII** (names, numbers, emails) anywhere public. This is a public,
  sanitized project; live instances with real data stay private. This is
  enforced: `node scripts/check-public-hygiene.mjs` scans this repo and both
  template submodules for live org names, live section codes, student-number
  patterns, real email addresses and em dashes, and the **Public hygiene**
  workflow fails the build on a hit. Run it before pushing. When it fires on
  something legitimate, fix the text rather than widening the pattern.
- The **Tests** workflow runs lint, the template tests, the intent goldens and the grading
  regressions on every push. See [AUDIT.md](AUDIT.md) for the alignment checks.
- Always `node --check` a changed `.mjs`; prefer a dry run before any write to a
  live gradebook or student repo.
