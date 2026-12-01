# Progress

_Last updated: 2026-12-01_ · **Mentor mode** (the author writes the code; agents guide and review)

> Narrative status. GitHub [issues](https://github.com/Mmolokii/surefetch/issues) and [milestones](https://github.com/Mmolokii/surefetch/milestones) are the system of record for individual pieces of work. The plan is [docs/BUILD_PROMPT.md](docs/BUILD_PROMPT.md).

## Milestones

| Milestone | Status |
|---|---|
| M0 · Foundations | 🟡 In progress |
| M1 · Typed requests | ⚪ Not started |
| M2 · Timeouts and cancellation | ⚪ Not started |
| M3 · Safe retries | ⚪ Not started |
| M4 · Hooks and ergonomics | ⚪ Not started |
| M5 · Release v1.0 | ⚪ Not started |

## M0 status

**Done**
- Initial setup: `package.json` (ESM only, Node ≥20, Zod 4 peer), strict `tsconfig.json`, empty `src/index.ts`, DESIGN.md template
- Plan written: [docs/BUILD_PROMPT.md](docs/BUILD_PROMPT.md) (decisions, shape, features, structure, stack, milestones, challenges, docs plan)
- 6 GitHub milestones (M0–M5) with "done when" tests, 30 issues with acceptance criteria, pointers and review checklists (#1–#30), 22 labels
- Repository rules: ruleset `main` (PRs required, squash only, linear history, no force-push or deletion, threads resolved), branches deleted on merge, Dependabot alerts and security updates, private vulnerability reporting; secret scanning and push protection were already on
- Process and community docs (#9): AGENTS.md, CLAUDE.md, CONTRIBUTING.md, SECURITY.md, CODE_OF_CONDUCT.md, LICENSE, this file, [docs/process/project-management.md](docs/process/project-management.md), ADR template and index

**Next**
- DESIGN.md v1 (#1) and the prior-art survey (#2), side by side
- ADR 0001, throw or return a Result (#3)

## Decisions pending (the author's)

- **Throw or return a Result** (#3). Blocks the error types in M1.
- **npm account and release tool** (#29), before M5. The `surefetch` name was unclaimed on npm on 2026-12-01.

## Known issues

- None yet.
