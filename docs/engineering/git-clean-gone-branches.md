## What it does

Cleans up local branches whose remote tracking branch has been deleted, including any associated worktrees. It fetches the latest remote state with `git fetch --prune`, identifies branches marked as gone in `git branch -vv` output, then prompts for confirmation before deleting them and removing any linked worktrees. The defining constraint is that deletion only happens after an explicit yes/no confirmation on the full list -- there is no multi-selection or per-branch choice.

## When to reach for it

You invoke this by typing `/git-clean-gone-branches`; the agent won't reach for it on its own. Reach for it when local branches keep piling up after their remotes have been pruned or deleted, and you want a single decision point to remove them all. For preventing stale work before it starts, use [`branch-discipline`](https://aihero.dev/skills-branch-discipline) instead, which enforces feature-branch creation and keeps `main` clean.

## Common questions

**Does it delete the currently checked-out branch?**

No. The discovery script skips branches marked with `*` in `git branch -vv`, since `git branch -D` can't delete the active branch anyway.

**What happens to worktrees?**

If a gone branch has an associated worktree (marked with `+` in `git branch -vv`), the skill removes that worktree first before deleting the branch. Only worktrees that aren't the main repo root are removed.

**Can I pick just some branches from the list?**

No. It's a yes-or-no decision on the entire list. If you want to keep one branch, decline and delete that one manually, then re-run.

**What if there are no gone branches?**

The script outputs `__NONE__`, and the skill reports that nothing was found and stops without asking.

## It's working if

- You see a list of branches whose remotes are gone, then a `Delete all of them? (y/n)` prompt
- Confirming deletes each branch and its worktree, reporting `Removed worktree:` and `Deleted branch:` lines
- Declining stops without deleting anything
- Running when no branches are gone reports `__NONE__` and does nothing

## Where it fits

A standalone reach-for-it-anytime skill for repo upkeep. It pairs naturally with [`branch-discipline`](https://aihero.dev/skills-branch-discipline): branch-discipline keeps new work off `main`, while git-clean-gone-branches removes branches whose work is already merged and remotes deleted. It sits off the main flow, alongside tools like [`prototype`](https://aihero.dev/skills-prototype) and [`handoff`](https://aihero.dev/skills-handoff). For the full skill map, see [ask-matt](https://aihero.dev/skills-ask-matt).