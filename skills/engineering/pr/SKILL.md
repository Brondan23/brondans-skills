---
name: pr
description: "Use when asked to create a pull request in GitHub for a given branch, generating a PR description with Summary, What, Why, How and Testing sections."
---

## Steps

1. Make sure you collect all required inputs before starting; if any are missing, ask for them:
   - Branch name (source), base branch (e.g. main), repository (owner/repo)
   - Title of the pull request
   - Brief description of the changes (what, why, how tested)
2. If information is missing, ask for it specifically — at most one combined question covering all missing items.
3. Create the PR description exactly according to this scheme:
   - **Summary**: One to two sentences giving an overall picture of the change.
   - **What**: Concrete list of the changes (files, components, behavior).
   - **Why**: Rationale or context (issue, bug, requirement, motivation).
   - **How**: Technical approach and key implementation details. Include Mermaid diagrams where useful.
   - **Testing**: How the change was or will be tested (tests, manual steps, coverage).
4. Check whether commit history or diff content was provided by the user; use them as the basis for the sections instead of inventing content. Never invent file names, commits, or test results.
5. Use for the section headings exclusively exactly these titles in this order: `Summary`, `What`, `Why`, `How`, `Testing` (each as H2 `##`). No synonymous or additional titles (in particular not "Changes", "Details", "Notes"), no other ordering variants.
6. Output the title and the full description as Markdown, ready to copy for PR creation. As the final step run the self-check (see below) and confirm it.
7. If actually creating the PR (if a CLI or tool is available), state which method was used; without tool execution, deliver only the text.

## Self-check before publishing (mandatory)

Before the PR description is output or the PR is created, run the following checks and confirm them after the output:

1. Does the description contain exactly five H2 sections with exactly these titles, in this order: `Summary`, `What`, `Why`, `How`, `Testing`?
2. Does it contain no deviating or additional section titles (e.g. "Changes")?
3. Does the `Testing` section concretely cover how it was or will be tested (tests named, manual steps, or explicitly "not yet tested")?
4. Do all file names, commit references, and testing statements come from the provided diff / commit history or user input — with no invented details?

If any item fails, fix the description before it is output or posted. The PR may only be created once all four items are confirmed.

## Example template (adopt as target form)

````markdown
# <Short, imperative title of the change>

## Summary
<One to two sentences giving the overall picture: what changes and what benefit it brings.>

## What
- <Concrete change: file/component and behavior, one bullet per point>

## Why
<Context or motivation; references issues, bugs, or requirements, e.g. "Fixes #42".>

## How
<Technical approach in 1–3 sentences, then bullet points if needed.>
<Mermaid diagram only if it genuinely clarifies the flow.>

```mermaid
flowchart LR
    A[Input] --> B{Condition}
    B -- yes --> C[Result A]
    B -- no --> D[Result B]
```

## Testing
- <Named unit/integration tests and what they cover>
- <Manual verification steps, if applicable; otherwise explicitly "not yet tested">
````

The examples in the template are placeholders, not prescribed wording — the structure (five H2 sections, exact titles, order) is binding.
