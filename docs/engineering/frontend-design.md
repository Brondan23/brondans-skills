## What it does

Frontend Design provides guidance for creating distinctive, intentional visual design for user interfaces that reflects the product's subject matter and avoids generic, templated defaults. It focuses on making deliberate aesthetic choices—color palette, typography, layout, and visual hierarchy—based on the specific product’s context rather than applying generic UI patterns.

## When to reach for it

Invocation mode: You invoke this by typing `/frontend-design`, or the agent reaches for it automatically when a UI design task fits.

Trigger boundary: reach for this when designing a UI or visual layout, especially when you need to move beyond wireframes to high‑fidelity mockups, choose colors and typography, or ensure the design aligns with the product’s domain and audience.

## Prerequisites

None required; the skill works in any working directory.

## <free-form middle>

### Role

A **design step** in the development flow: `grill-with-docs → to-spec → to-tickets → implement → code-review`. It is a **standalone** skill that can be reached at any stage where visual direction is needed.

### Neighbours

The primary neighbours are `/grill-with-docs` (for refining the design brief) and `/implement` (for turning the design into code). Use `/frontend-design` instead of `/grill-with-docs` when you have a working directory and want a paper trail; otherwise use `/grill-with-docs`.

### The map

Point to [ask-matt](https://aihero.dev/skills-ask-matt), the router over all skills, so this page remains a node in the overall system.

## Common questions

- **The wiki.** If `~/repos/matt/personal-wiki` exists, read `wiki/audience/` for confusion points; quote the asker's question rather than the wiki summary.
- **This repo's issues.** Search for “frontend-design” in issues; each opened issue typically requests design advice or critique.
- **CHANGELOG.md.** Any recent rename or move of the skill appears here; the page must explain the new location or behavior.

## It's working if

- You see a design plan that references the product’s domain, audience, and primary job before choosing colors or typography.
- The visual output shows deliberate choices (e.g., a specific color palette, a clear typographic scale, a purposeful layout) rather than generic defaults.
- Screenshots or design files capture the intended aesthetic direction without needing to re‑explain choices later.

## Where it fits

- **Role:** a **design step** in the development flow; it sits between concept clarification (`grill-with-docs`) and implementation (`implement`), providing the visual direction needed for developers to build the UI.
- **Neighbours:** primary neighbours are `/grill-with-docs` (design brief refinement) and `/implement` (code creation). Use `/frontend-design` instead of `/grill-with-docs` when a working directory exists; otherwise use `/grill-with-docs`.

Check that the page follows the conventions: absolute links, no author mention, leading words used, multi‑way branches are a list, and the “It's working if” bullets are checkable without opening the SKILL.md.