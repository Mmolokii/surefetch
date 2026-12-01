# Contributing to surefetch

Thanks for your interest. surefetch is a learning project built in the open: the author writes the code, and the bar for every change is production quality.

## Before you start

- Read [AGENTS.md](AGENTS.md) (commands, rules, never-do list) and [DESIGN.md](DESIGN.md).
- Until v1.0.0, the author is building the core themself, so **code PRs from others aren't being accepted yet**. Bug reports, questions about the design and pointers to prior art are very welcome as issues.
- **Security problems go through [SECURITY.md](SECURITY.md)**, never a public issue.

## Setup

Requires Node 20 or later and pnpm 12 (pinned in `package.json`).

```bash
corepack enable
```

```bash
pnpm install
```

```bash
pnpm typecheck
```

Once #5 lands, `pnpm ci` runs every CI step locally, in the same order as CI. It must pass before a PR is opened.

## Making a change

1. Start from an issue with acceptance criteria. Anything over half an hour gets an issue first.
2. Branch from `main`: `feat/<issue>-short-slug`, `fix/…`, `docs/…`, `ci/…`, `chore/…`, `refactor/…`, `test/…`.
3. Commit in small steps using [Conventional Commits](https://www.conventionalcommits.org/): `feat(retry): honour Retry-After`. Scopes match area names: `core`, `schema`, `errors`, `timeout`, `retry`, `hooks`, `testing`, `ci`, `packaging`, `docs`.
4. Add tests. Behaviour gets a test against the local test server, and public types get a type-level test. A bug fix includes a test that failed before the fix.
5. Update the docs the change affects, and write an ADR for any decision someone might later ask "why?" about.
6. Open a PR with the template filled in. The title is a conventional commit and becomes the squash-merge message.
7. Every review finding is fixed, or answered with a reason, before merge.

## Code style

Biome formats and lints (from #5). Prefer the platform: web-standard `fetch`, `Headers`, `URL` and `AbortSignal`. A new runtime dependency needs a one-line justification and the alternative you considered, in the PR.
