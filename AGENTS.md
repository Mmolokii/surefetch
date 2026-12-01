# AGENTS.md

Instructions for AI coding agents (and humans) working in this repository. Read this before changing anything. The repo is public, and every commit, PR and issue is visible.

surefetch is a typed HTTP client for TypeScript: typed responses, typed errors, timeouts, and retries that won't repeat a side effect. Start with [DESIGN.md](DESIGN.md) and the plan in [docs/BUILD_PROMPT.md](docs/BUILD_PROMPT.md). Current state: [PROGRESS.md](PROGRESS.md).

## Mentor mode: read this first

**The author writes the code.** This project is how the author learns to build a production-grade library, so the work has to be theirs.

Agents **do**:
- Explain concepts, specs and trade-offs, and point to primary sources (RFC 9110, MDN, the WHATWG Fetch standard, library source code).
- Review every PR strictly against its issue's acceptance criteria and review checklist, this file's never-do list, and production standards.
- Ask questions that expose a gap ("what happens if the body is a stream and the first attempt fails?").
- Argue the other side of a decision before the author commits to it in an ADR.
- Write process and community docs when the author asks.

Agents **don't**:
- Write or push implementation, tests or CI config. Not in a commit, not in a PR, not as a "suggested fix" that's really the whole solution.
- Make a decision that belongs to the author (ADRs, DESIGN.md, the public API).
- Give a snippet unless the author asks for one. When they do, keep it to the smallest illustration of the idea, not their feature.

## Setup (exact commands)

Requires Node 20 or later and pnpm 12 (pinned in `package.json`; `corepack enable` picks it up).

```bash
pnpm install
```

```bash
pnpm typecheck
```

## Commands

| Task | Command | Status |
|---|---|---|
| Type-check | `pnpm typecheck` | Available |
| Build to `dist/` | `pnpm build` | Available |
| Lint and format check | `pnpm lint`, `pnpm format:check` | Planned in #5 |
| Tests, type tests, coverage tiers | `pnpm test`, `pnpm test:coverage` | Planned in #5 |
| Package checks (publint, attw) | `pnpm check:package` | Planned in #5 |
| **The whole CI gate, locally** | `pnpm ci` | Planned in #5 |

Update this table in the PR that adds or changes a command.

## Where things live

| Path | What |
|---|---|
| `src/` | The library. `src/index.ts` holds public exports only. Suggested layout in [BUILD_PROMPT §4](docs/BUILD_PROMPT.md#4-project-structure-suggested) |
| `test/` | Tests and the local HTTP test server (#10) |
| `examples/` | Runnable, type-checked recipes (#26) |
| `docs/adr/` | Decisions ([index](docs/adr/README.md)) |
| `docs/process/` | [How work is run](docs/process/project-management.md) |

## Enforced by tooling

| Rule | Enforced by |
|---|---|
| Strict TypeScript (`strict`, `exactOptionalPropertyTypes`, `noUncheckedIndexedAccess`, `verbatimModuleSyntax`) | `tsconfig.json`, `pnpm typecheck` |
| No direct pushes to `main`; PRs required; squash only; linear history | Repository ruleset `main` ([process §5](docs/process/project-management.md#5-repository-rules)) |
| Secrets never pushed | Secret scanning with push protection |
| Lint, format, tests, coverage tiers, package checks | Planned in #5 |
| CI on Node 20/22/24; actions pinned to SHAs | Planned in #6 |
| Conventional PR titles; PRs close an issue | Planned in #7 (`pr-hygiene.yml`) |
| CodeQL, dependency review, zizmor | Planned in #8 |

## Never do

These can't all be enforced by tooling. Breaking one is a bug, even if CI is green.

**Correctness of the promise**
1. **Never retry a non-idempotent request that has no idempotency key.** Not after a network error, not after a timeout. This is the tagline.
2. **Never report a caller's abort as a timeout**, or a timeout as an abort. Callers branch on the difference.
3. **Never let `any` reach a public type.** Unvalidated data is `unknown`.
4. **Never leave anything running** after a call settles: timers, signal listeners, unread response bodies.
5. **Never put credentials in an error** message, `cause` or serialised form: no `Authorization` or cookie values, and secret-looking query parameters redacted.

**Honesty**
6. **Never fabricate a number.** Bundle sizes, timings and coverage come from a command you ran, with its output.
7. **Never hide a failing exit code** (`cmd | tail`, `|| true`).
8. **Never weaken a gate to get green:** lowering coverage, skipping a test, disabling a lint rule, loosening the ruleset. If a gate is wrong, change it in its own PR that says why.
9. **Never claim a guarantee the tests don't prove.** Every README guarantee links to its test.

**Process**
10. **Never start work over 30 minutes without an issue** that has acceptance criteria.
11. **Never add a runtime dependency without justifying it** in the PR: one line on why, and the alternative considered.
12. **Never edit the decision of an accepted ADR.** Write a new one that supersedes it.
13. **Never push to `main`, force-push a shared branch, or merge with `--admin`.**
14. **Never commit `.env` or any secret, and never add AI attribution** (`Co-Authored-By`, "Generated with") to commits or PRs.
15. **Never write the author's implementation** (see Mentor mode above).

## How to deliver a change

1. Take an issue and create a branch: `feat/<issue>-slug`, `fix/…`, `docs/…`, `ci/…`, `chore/…`, `test/…`.
2. Make small conventional commits (`feat(retry): honour Retry-After`).
3. Run `pnpm ci` (once #5 lands) and make sure it passes.
4. Open the PR with the template filled in: `Closes #<issue>`, how it was tested (real output), risk and rollback.
5. Get it reviewed. Fix or answer every finding.
6. A PR is ready when every check is green **and** `gh pr view --json mergeStateStatus` says `CLEAN`.

## How to review a PR

1. Read the linked issue first: goal, acceptance criteria, review checklist.
2. Check that each criterion is demonstrated in the PR, not just claimed.
3. Check the never-do list, the public types (hover them; look for `any`, poor names, missing exports) and the tests (every error path, no sleeps, no network).
4. Report findings ranked by severity, each with the failure scenario. Say what's good as well, briefly.
5. Explain why a finding matters and point to a source. Don't hand over the fix.
