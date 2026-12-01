# Build prompt: surefetch, a typed HTTP client for TypeScript

> **How to use this file**
> Open Claude Code in the repo root and say: *"Read docs/BUILD_PROMPT.md and PROGRESS.md, then tell me what's next."*
> The author writes the code. Agents guide, explain and review (see §0.1 and §11). Work one issue at a time; each issue ends with a PR that is reviewed and merged.

---

## Project settings

```yaml
display_name: surefetch
package: surefetch                 # unclaimed on npm as of 2026-12-01
tagline: "A typed HTTP client for TypeScript: typed responses, typed errors, timeouts and retries that won't charge anyone twice."
github_repo: "git@github-personal:Mmolokii/surefetch.git"   # public
author: "Mmoloki Kgololosego"
license: MIT
language: TypeScript 7 (strict, exactOptionalPropertyTypes, noUncheckedIndexedAccess)
module_format: ESM only
package_manager: pnpm 12 (pinned in package.json)
node: ">=20"                       # to be confirmed against the APIs used in ADR 0002 (#4)
schema_library: "zod ^4 as a peer dependency"   # to be confirmed in ADR 0003 (#4)
```

---

## 0. Decisions agreed in the first session (2026-12-01)

These override anything below that disagrees with them.

1. **Mentor mode.** The author writes all of the code, tests and CI config. Agents explain, point to sources, and review every PR against its acceptance criteria and production standards. They don't write the implementation. The process and community docs were written by an agent at the author's request. DESIGN.md, the prior-art survey and every ADR that records a decision are the author's.
2. **Same process as Lockstep and Trapline**, in Trapline's lighter form: GitHub milestones with a "done when" test, Task-template issues with acceptance criteria, one PR per issue, squash merges, ADRs for decisions, `PROGRESS.md` kept current. There is no project board and no epics; the library is small enough for milestones and labels to carry it.
3. **The tagline is a promise that must be tested.** "Retries that won't charge anyone twice" is proved by the double-charge suite (#24), where a test server counts charges. The README links to that suite. If the suite can't prove a claim, the claim comes out of the README.
4. **Design before tooling.** M0 starts with DESIGN.md (#1), the prior-art survey (#2) and ADR 0001 (#3). Tooling and CI follow, so the design shapes the config rather than the other way round.
5. **Open: throw or return a Result** (#3). Every public signature depends on this. No M1 code that exposes errors is written until ADR 0001 is accepted.

---

## 1. Name and tagline

**surefetch**: *A typed HTTP client for TypeScript: typed responses, typed errors, timeouts and retries that won't charge anyone twice.*

---

## 2. High-level shape

This is a sketch so the milestones make sense. [DESIGN.md](../DESIGN.md) is the authority and wins wherever the two disagree.

```
 caller ─▶ client.get/post(...)                       (M1: client, request building)
              │
              ▼
   ┌──────────────── one call, bounded by the total deadline (M2) ────────────────┐
   │                                                                               │
   │   attempt ─▶ beforeRequest hooks (M4) ─▶ fetch, per-attempt timeout (M2)     │
   │                                              │                                │
   │                                              ▼                                │
   │                          read body ─▶ parse ─▶ validate with schema (M1)      │
   │                                              │                                │
   │                    failed? ─▶ retry policy (M3): safe to retry? key present?  │
   │                                 │ yes: back off (jitter, Retry-After), again  │
   │                                 │ no                                          │
   └─────────────────────────────────┼─────────────────────────────────────────────┘
                                     ▼
                 typed data, or exactly one typed error (shape set by ADR 0001)
```

---

## 3. Feature breakdown

### v0.x: built milestone by milestone

| Milestone | What a user gets |
|---|---|
| M1 | Typed GET/POST with a base URL and default headers, typed path params, query objects, JSON bodies, schema-validated responses, a typed error for every failure |
| M2 | Per-attempt timeouts, a deadline for the whole call, cancellation with a caller's `AbortSignal`, and nothing left running afterwards |
| M3 | Retries for safe requests only, backoff with jitter, `Retry-After`, idempotency keys that make POST safe to retry, an `onRetry` hook |
| M4 | `beforeRequest` / `afterResponse` hooks (auth refresh, logging), runnable recipes |

### v1.0: production-ready

- Proven on every runtime ADR 0002 lists, from the packed tarball
- A bundle-size budget enforced in CI
- Published from CI with npm provenance and no long-lived token
- A README where every guarantee links to the test that proves it

### Future ideas (not committed)

Each needs an issue and a check against DESIGN.md's non-goals before any work: typed endpoint maps (or OpenAPI types), request de-duplication, a circuit breaker, OpenTelemetry spans through hooks, upload and download progress.

---

## 4. Project structure (suggested)

A starting point, not a rule. Change it as the code takes shape, and update this section when you do.

```
src/
  index.ts          public exports only
  client.ts         createClient, option merging            (M1)
  request.ts        URL joining, path params, query, body   (M1)
  response.ts       body reading and parsing                (M1)
  schema.ts         validation and type inference           (M1)
  errors.ts         the error types                         (M1)
  timeout.ts        per-attempt timeout, deadline, signals  (M2)
  retry.ts          policy, backoff, Retry-After            (M3)
  hooks.ts          request and response hooks              (M4)
test/
  server.ts         local HTTP test server                  (M1, #10)
  *.test.ts         unit and integration tests
  *.test-d.ts       type-level tests
examples/           runnable, type-checked recipes          (M4)
docs/
  adr/              decisions
  process/          how the project is run
```

---

## 5. Tech stack

| Choice | Why | Decided in |
|---|---|---|
| TypeScript 7, strict plus `exactOptionalPropertyTypes` and `noUncheckedIndexedAccess` | The library's value is its types; the strictest settings catch the bugs users would otherwise hit | `tsconfig.json` (initial setup) |
| ESM only | Node ≥20 and every modern runtime load ESM; dual packages cause the "two copies of the package" bug | `package.json` (initial setup) |
| Web-standard `fetch`, `Headers`, `AbortSignal` only | Runs anywhere `fetch` does, with no HTTP dependency | ADR 0002 (#4) |
| Zod 4 as a peer dependency, or Standard Schema | Users bring their own schema library version | ADR 0003 (#4) |
| pnpm | Strict dependency resolution, fast installs; matches the author's other projects | `package.json` |
| Biome | Lint and format in one fast tool | #5 |
| Vitest | Native ESM and TypeScript, type-level tests, v8 coverage | #5 |
| publint and `@arethetypeswrong/cli` | Catch packaging mistakes that only show up in consumers' projects | #5 |

**Runtime dependencies:** the aim is none. Adding one needs a written reason and the alternative considered (§11).

---

## 6. Implementation plan

Each milestone is several PRs, one per issue, and ends with its "done when" test. The milestone descriptions on GitHub match these lines word for word.

**Cut line:** the core is **M0 to M3**: typed requests, timeouts and safe retries with the double-charge suite. M4 and M5 are ergonomics and distribution.

### M0 · Foundations (#1–#9)
- DESIGN.md v1 (#1), prior-art survey (#2), ADR 0001 throw or Result (#3), ADRs 0002 and 0003 runtime targets and schema interface (#4)
- Tooling and `pnpm ci` (#5), CI on Node 20/22/24 (#6), PR hygiene, labels, templates, Dependabot and CODEOWNERS (#7), security workflows (#8)
- Process and community docs (#9)
- **Done when:** `pnpm ci` passes locally, CI is green on a PR and is a required check, and DESIGN.md has answered the throw-or-Result question.

### M1 · Typed requests (#10–#15)
- Local HTTP test-server harness (#10), client factory (#11), path params, query strings and JSON bodies (#12), schema validation and inferred types (#13), error taxonomy (#14), response body handling (#15)
- **Done when:** a typed GET and POST against the local test server return parsed, typed data, and a response that fails its schema gives a typed error naming the failing path.

### M2 · Timeouts and cancellation (#16–#18)
- Per-attempt timeout and total deadline (#16), composing the caller's `AbortSignal` (#17), leak and resource checks (#18)
- **Done when:** each limit is enforced on headers and body, each case gives the right error type, and tests prove no timers, listeners or sockets leak.

### M3 · Safe retries (#19–#24)
- ADR 0004 retry policy (#19), retry engine with backoff and jitter (#20), Idempotency-Key (#21), Retry-After (#22), `onRetry` hook (#23), double-charge scenario suite (#24)
- **Done when:** only safe requests are retried, a POST whose connection drops after the server committed is never charged twice (the test server counts charges), and Retry-After is honoured within the deadline.

### M4 · Hooks and ergonomics (#25–#26)
- `beforeRequest` and `afterResponse` hooks (#25), runnable recipes (#26)
- **Done when:** a token-refresh hook and a redacting logger work in examples that are type-checked and tested in CI.

### M5 · Release v1.0 (#27–#30)
- Runtime smoke tests (#27), bundle-size budget and package checks (#28), publishing with provenance (#29), README, API reference and v1.0.0 (#30)
- **Done when:** the published package passes smoke tests on Node 20/22/24, Bun, Deno and three browsers, ships with npm provenance, and every README claim links to a test.

---

## 7. Key technical challenges

| Challenge | Why it's hard | Where it's handled |
|---|---|---|
| Telling failures apart | `fetch` rejects with a `TypeError` for network failures and a `DOMException` for aborts and timeouts, and the details differ between Node (undici), browsers, Bun and Deno. A caller abort must never look like a timeout. | #14, #17, #27 |
| Retrying without side effects twice | A request can fail *after* the server has acted on it. Only idempotent methods, or requests carrying an idempotency key the server honours, are safe to repeat. | ADR 0004 (#19), #21, #24 |
| Bodies that can't be replayed | A `ReadableStream` body is consumed by the first attempt, so a retry has nothing to send. | ADR 0004 (#19), #20 |
| Leaks | Uncleared timers, listeners left on a long-lived signal, and unread response bodies that pin connections in undici's pool. None of these fail a normal test. | #15, #17, #18 |
| Types without `any` | Path params from template literals, schema output types and option types under `exactOptionalPropertyTypes` have to infer well and stay fast for the compiler. | #12, #13, type tests in #5 |
| Time | Backoff, deadlines and `Retry-After` dates need a controllable clock, or the tests are slow and flaky. | #20, #22 |

---

## 8. Documentation plan

| Document | Contents | Lands in |
|---|---|---|
| `README.md` | What surefetch is, honest status, quick start (once it exists), guarantees linked to tests | M0 (pre-alpha), rewritten in #30 |
| `DESIGN.md` | Problems with plain `fetch`, the API, goals, non-goals, open questions, decisions log | #1, kept current |
| `docs/prior-art.md` | ky, ofetch, axios, wretch, up-fetch compared on errors, retries, timeouts, validation, size | #2 |
| `docs/adr/` | One ADR per decision someone could ask "why?" about | Ongoing |
| `docs/process/project-management.md` | How work is run | M0 |
| `examples/` | Runnable recipes, checked in CI | #26 |
| API reference | Generated from the source | #30 |
| `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` | Setup and change process; vulnerability reporting; conduct | M0 |
| `AGENTS.md` | Instructions for agents and humans: commands, rules, never-do list, mentor mode | M0 |

---

## 9. Portfolio positioning

- **One line:** "Built surefetch, a TypeScript HTTP client whose retries are proven not to repeat side effects: idempotency keys, Retry-After and deadlines, tested against a server that counts charges."
- **Lead with the hard parts,** not the feature list: failure taxonomy across runtimes, retry safety, resource leaks, type inference.
- **Show the discipline:** ADRs, a design doc written before code, type-level tests, coverage tiers, CI that matches local, provenance on publish.
- **Talking points to prepare:** why not just use ky or axios (the prior-art survey answers it); throw vs Result and why you chose; what "idempotent" means in RFC 9110 and why POST isn't; how you proved nothing leaks.

---

## 10. First concrete steps

1. Merge the docs PR that closes #9.
2. Write DESIGN.md v1 (#1) and the prior-art survey (#2), side by side.
3. Decide throw or Result in ADR 0001 (#3).
4. Write ADRs 0002 and 0003 (#4).
5. Set up tooling (#5), then CI (#6), PR hygiene (#7) and security workflows (#8). Add the CI jobs as required checks on the `main` ruleset.
6. Start M1 with the test-server harness (#10).

---

## 11. Working agreement

- **Mentor mode.** The author writes the code. Agents explain, point to specs and docs, and review. They show a snippet only when asked for one, and never push implementation to the repo.
- **Reviews are strict.** Every PR is checked against its issue's acceptance criteria and review checklist, the never-do list in [AGENTS.md](../AGENTS.md), and production standards: correctness, tests for every error path, public types, docs.
- **Never fabricate numbers.** Bundle sizes, timings and coverage come from commands actually run, with their output.
- **Runtime dependencies need a reason:** one line on why and the alternative considered, in the PR.
- **Record decisions** as ADRs. An accepted ADR's decision is never edited; a new one supersedes it.
- **Run things.** `pnpm ci` (once #5 lands) before every PR; paste the result.
- **Git:** one branch per issue (`feat/<issue>-slug`); conventional commits; PRs say what, why, how it was tested (real output) and the risk. **No AI attribution in commits or PRs.** `main` is protected.
- **Keep `PROGRESS.md` current.**
