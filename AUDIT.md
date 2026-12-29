# AUDIT.md: the alignment runbook

Checks that this repo still obeys its own rules. [CLAUDE.md](CLAUDE.md) defines them; if a check
here disagrees with it, CLAUDE.md wins and this file gets fixed. Run from the repo root with the
submodules checked out.

| Check | Command | Pass bar |
| --- | --- | --- |
| No live identifiers, no em dashes | `node scripts/check-public-hygiene.mjs` | clean |
| Nothing from the deny list, in the tree or history | `HYGIENE_DENY_FILE=<file> node scripts/check-public-hygiene.mjs --history` | clean, not skipped |
| Lint | `npx oxlint@1.100.0 --deny-warnings` | no output |
| Engine tests | `node --test teacher-template/tools/tests/*.test.mjs` | 0 fail |
| Intent goldens | `node console/scripts/check-intents.mjs` | byte match |
| Grading regressions | `node console/scripts/check-review-readiness.mjs` | every line ok |
| No live-instance data tracked | `git ls-files console/classes console/out console/grader.config.json` | empty |
| Submodule pins match their main | `git submodule status` | no `+` or `-` prefix |

Report findings as `file:line`, what, and fixed or flagged. The quality half of an audit is the
published [AUDIT-STANDARD](https://portfolio.tjakoen.com/standards/audit-standard).
