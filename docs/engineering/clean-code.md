## What it does

`clean-code` is the default engineering standard for the code you write, change, or review. It covers the decisions a linter cannot: names that reveal intent, small units at one level of abstraction, separated concerns, explicit side effects, errors treated as design, duplication removed at the right level, and refactoring that keeps behaviour intact.

It is a standard, not a process: it does not decide what to build or how to sequence the work. [tdd](https://aihero.dev/skills-tdd) owns the red-green loop and the test seams, and [code-review](https://aihero.dev/skills-code-review) owns enforcement over a diff. `clean-code` is the bar both of them point at.

## When to reach for it

Type `/clean-code`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) reaches for it automatically when code quality is the task: writing or changing code, refactoring for clarity, improving names, reducing duplication, tightening error handling, or reviewing maintainability.

| Your situation | Reach for |
| --- | --- |
| You are writing or changing production code and want it clean as it lands | `clean-code` |
| You want the code built test-first | [tdd](https://aihero.dev/skills-tdd), which owns the loop and hands production-code quality to `clean-code` |
| You want a diff or branch reviewed | [code-review](https://aihero.dev/skills-code-review), which carries `clean-code` as its Standards baseline |
| The question is the shape of a module, not the quality of its code | [codebase-design](https://aihero.dev/skills-codebase-design) |
| The code is a throwaway prototype | [prototype](https://aihero.dev/skills-prototype), which is exempt by design |

## The bar, not the phase

The skill's leading idea is **leave the code cleaner**. Every change should improve at least one of clarity, naming, simplicity, cohesion, testability, error handling, duplication, or separation of concerns. Code that merely works is not done.

That makes it a standard applied while code is written, not a cleanup pass bolted on at the end. [implement](https://aihero.dev/skills-implement) and [implement-spec](https://aihero.dev/skills-implement-spec) load it before the build. [code-review](https://aihero.dev/skills-code-review) enforces it afterwards, so the same rules do not have to be pasted into every skill.

## Where refactoring happens

`clean-code` wants weak names improved and dead code removed in the area you touch. [tdd](https://aihero.dev/skills-tdd) has no dedicated refactor phase. The boundary between them is:

- inside a red-green slice, improve the code you are already changing once the test is green;
- leave a dedicated refactor pass and repo-wide restructuring to [code-review](https://aihero.dev/skills-code-review).

This keeps the loop fast without freezing the code around it.

## Common questions

**Does it replace tdd?**

No. `tdd` owns the red-green loop, the test seams, and the anti-patterns that make a suite worthless. `clean-code` owns the quality of the production code those tests drive. Asking for TDD should fire [tdd](https://aihero.dev/skills-tdd); `clean-code` is what the implementation is held to.

**Does it override my repo's coding standards?**

No. The repo always wins. `code-review` always carries `clean-code` as the default baseline, and a documented repo standard overrides it where the two conflict. Write repo rules for what is genuinely local, not for what `clean-code` already says.

**Does it apply to a prototype?**

No. Throwaway code exists to answer a question, and polish would slow that down. [prototype](https://aihero.dev/skills-prototype) is exempt. The validated decision folds into real code under `clean-code`.

**Do I have to read the reference every time?**

No. `SKILL.md` is the operating contract. The reference expands a rule when it needs interpretation, gives examples, and covers non-obvious design decisions. Read it on demand, not by default.

## It's working if

- Names reveal intent, and a reviewer does not have to ask what a variable or function holds.
- The changed area is cleaner than before, not just functional.
- Errors carry diagnostic context, and the happy path stays readable.
- Duplication is removed at the right level, not merged into an unstable abstraction.
- Review findings can cite a specific `clean-code` rule, the way they cite a repo standard or a named smell.

## Where it fits

`clean-code` is a **vocabulary layer underneath** the build, not a chain step. It runs beneath the whole main flow:

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

[implement](https://aihero.dev/skills-implement) and [implement-spec](https://aihero.dev/skills-implement-spec) apply it while building. [tdd](https://aihero.dev/skills-tdd) keeps the loop and hands production-code quality to it. [code-review](https://aihero.dev/skills-code-review) enforces it as the Standards baseline, and [retro](https://aihero.dev/skills-retro) treats it as the default the repo extends rather than repeats. [ask-matt](https://aihero.dev/skills-ask-matt) routes across the whole set when you are unsure which skill the situation wants.
