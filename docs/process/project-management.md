# How work is run

A solo project run the way a small team would run it, so the history is reviewable. The author writes the code; agents guide and review ([BUILD_PROMPT §0.1](../BUILD_PROMPT.md#0-decisions-agreed-in-the-first-session-2026-12-01)).

## 1. Units of work

- **Milestones** (M0–M5) come from [BUILD_PROMPT §6](../BUILD_PROMPT.md#6-implementation-plan). Each has a "done when" exit test, pasted into the GitHub milestone description, and closes only when that test passes.
- **Issues** are the unit of work. Each has one goal, acceptance criteria that are observable and testable, pointers, a review checklist, one milestone label and at least one area label.
- **PRs** close exactly one issue (`Closes #N`), enforced by `pr-hygiene.yml` once #7 lands. Trivial fixes may use the `no-issue` label instead.

## 2. Flow

1. Write or pick the issue before starting anything over 30 minutes. If the acceptance criteria are wrong, fix the issue first.
2. Branch from `main`: `feat/<issue>-slug`, `fix/…`, `docs/…`, `ci/…`, `chore/…`, `test/…`.
3. Small conventional commits; `pnpm ci` green before pushing.
4. Open the PR with the template filled in: real test output, risk and rollback.
5. **Review.** Ask for a review (or run `/code-review`). Every finding is fixed, or answered with a reason, before merge.
6. Merge when every check is green and `gh pr view --json mergeStateStatus` says `CLEAN`. Squash only.
7. Update `PROGRESS.md` in the PR that changes a milestone's status.

## 3. Definition of done

A change is done when:
- Every acceptance criterion is demonstrated in the PR (test output, type-test output, or command output).
- Every item on the issue's review checklist holds.
- `pnpm ci` passes and all required checks are green.
- Public types, docs and ADRs are updated where behaviour or decisions changed.
- Any shortcut taken is logged as an issue.

## 4. Labels

Labels classify what an issue *is*. They live on GitHub today and move to `.github/labels.json`, synced by `labels.yml`, in #7.

| Label | Meaning |
|---|---|
| `bug`, `enhancement`, `documentation` | Kind of change |
| `area:core`, `area:schema`, `area:errors`, `area:timeout`, `area:retry`, `area:hooks`, `area:testing`, `area:ci`, `area:packaging`, `area:docs` | Part of the library or repo it touches |
| `M0`–`M5` | Milestone, mirrored as a GitHub milestone |
| `needs-adr` | Blocks merge until the ADR lands |
| `user-decision` | Blocked on a decision only the author can make |
| `no-issue` | A PR that doesn't need a linked issue (trivial fix) |

## 5. Repository rules

Set on GitHub on 2026-12-01:
- Ruleset `main`: no deletion, no force-push, linear history, PR required with all review threads resolved, squash only. Required status checks are added when CI exists (#6, #7, #8).
- Squash commits take the PR title and body; branches are deleted after merge.
- Secret scanning with push protection, Dependabot alerts and security updates, and private vulnerability reporting are on.
