## What it does

`branch-discipline` is a hard gate before code changes. It stops work from happening on `main` and makes sure the work moves to a feature branch created from the correct base.

The defining constraint is that `main` is off limits for code changes. If the current branch is `main` or `master`, the work does not proceed until a properly named feature branch exists.

## When to reach for it

Type `/branch-discipline`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) reaches for it automatically before making code changes.

| Your situation | Reach for |
| --- | --- |
| You are about to edit code and might still be on `main` | `branch-discipline` |
| You need to create a branch for an issue with a consistent name | `branch-discipline` |
| You need to recover from work started on the wrong branch | `branch-discipline` |
| You are deciding what to build or how to review it | A flow skill such as [implement](https://aihero.dev/skills-implement) or [code-review](https://aihero.dev/skills-code-review) |

## The gate

The skill's leading word is **gate**. Before code changes, check the current branch. A feature, fix, chore, docs, refactor, or test branch can proceed. `main` cannot.

When a branch must be created, the skill uses a consistent naming convention:

```txt
type/issue-<number>-<short-description>
```

Examples include `feature/issue-123-user-authentication` and `fix/issue-456-login-redirect-loop`. The branch is created from an up-to-date base, pushed for tracking, and then the work continues there.

## Common questions

**Does this only apply to new features?**

No. It applies to any code change: features, fixes, refactors, tests, docs, and maintenance work. The gate is about protecting `main`, not about the kind of change.

**What if I already made changes on `main`?**

Stop and move the work to a feature branch before continuing. The skill includes recovery steps for stale or misplaced work so the changes land on the right branch instead of being committed on `main`.

**Can I work on a branch based on another feature branch?**

Yes, when the work depends on in-progress work. Create the new branch from that base branch, make the dependency explicit in the issue or PR context, and keep the branch purpose narrow.

## It's working if

- `git branch --show-current` shows a non-`main` branch before code changes start.
- New work branches follow the `type/issue-<number>-<short-description>` pattern.
- Commits for the task land on the feature branch, not on `main`.
- A PR or merge happens from the feature branch after the work is ready.

## Where it fits

`branch-discipline` is a **reach-for-it-anytime guardrail** that sits in front of code-changing work. It is most relevant before [implement](https://aihero.dev/skills-implement) or [implement-spec](https://aihero.dev/skills-implement-spec) starts editing code, and before any manual fix that would otherwise land on `main`.

- [implement](https://aihero.dev/skills-implement) builds the ticket or spec once the work is on the right branch.
- [pr](https://aihero.dev/skills-pr) shapes the pull request body after the branch work is ready to review.

[ask-matt](https://aihero.dev/skills-ask-matt) routes across the whole set when you are unsure which skill the situation wants.
