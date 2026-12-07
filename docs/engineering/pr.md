## What it does

`pr` defines the shape of a pull request body and the checks to run before publishing it. It is a format reference, not a full PR workflow: it does not decide what goes into the change, but it tells the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) how to structure the title and description when a PR is being written.

The defining constraint is that the body follows a fixed five-section structure. Instead of free-form prose, the PR description uses the exact H2 headings `Summary`, `What`, `Why`, `How`, and `Testing`, in that order, grounded in the actual diff or commit history.

## When to reach for it

Type `/pr`, or the agent reaches for it automatically when it is writing a PR body.

| Your situation | Reach for |
| --- | --- |
| A branch is ready and needs a clear PR description | `pr` |
| The code is written but has not been reviewed yet | [code-review](https://aihero.dev/skills-code-review) first, then `pr` |
| You need to decide what work belongs in the change | [to-spec](https://aihero.dev/skills-to-spec) or [implement](https://aihero.dev/skills-implement), then `pr` |

## The template

The skill's leading structure is a five-section PR body. The required sections are:

- **Summary**: one or two sentences that give the overall picture of the change.
- **What**: concrete changes, such as files, components, or behavior.
- **Why**: the rationale, issue, bug, requirement, or motivation.
- **How**: the technical approach and key implementation details, with a Mermaid diagram only when it clarifies the flow.
- **Testing**: how the change was tested, how it will be tested, or an explicit note that it was not tested yet.

Before publishing, the skill runs a self-check: the five headings are present in the right order, there are no extra section titles, testing is concrete, and every file name, commit reference, or test claim comes from the provided diff, commit history, or user input.

## Common questions

**Does it create the PR for me?**

Only if a PR-creation tool or CLI is available and you asked for it. Otherwise it produces the title and Markdown body ready to copy. It also states which method was used when it actually creates the PR.

**Can it invent missing details to make the PR look complete?**

No. If required inputs are missing, it asks for them. It must not invent file names, commits, or test results, and it should base the sections on the diff or commit history you provided.

**My repo already has a PR template. Which one wins?**

`pr` defines this five-section structure and does not look for a repo template by itself. If your repo requires a different template, make that rule explicit in the repo's agent instructions so the agent knows which structure to follow.

**Do I have to include a Mermaid diagram?**

No. The `How` section can include a Mermaid diagram when it genuinely clarifies the flow. Skip it when text is clearer.

## It's working if

- The PR body starts with `## Summary` and contains exactly the five required H2 sections in order.
- The `Testing` section says what was tested, what to test manually, or that it was not tested yet.
- File names, commits, and test claims match the real diff or commit history.
- A reviewer can understand the change, reason, approach, and verification without reading the whole diff first.

## Where it fits

`pr` is a **reach-for-it-anytime format reference** used when work is ready to be presented as a pull request. It usually comes after [code-review](https://aihero.dev/skills-code-review), once the change is ready to describe.

- [code-review](https://aihero.dev/skills-code-review) checks the change before it is packaged for review.
- [implement](https://aihero.dev/skills-implement) produces the commits and branch work that the PR describes.

[ask-matt](https://aihero.dev/skills-ask-matt) routes across the whole set when you are unsure which skill the situation wants.
