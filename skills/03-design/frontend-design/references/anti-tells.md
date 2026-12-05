# Visual Review

Use this reference when refining a UI or checking a new design. Start with the most important flow and review problems in user-impact order.

| Review area | Look for | Evidence |
|---|---|---|
| Hierarchy | Competing primary actions, supporting text that dominates, decorative copy | Find the next action with representative content and with accent color removed or reduced. |
| Layout | Weak grouping, missing alignment, filler labels explaining relationships | Compare wide and narrow renders with representative content. Temporarily hide repeated explanatory text and check if visual grouping and order still communicate the relationship. |
| Typography and color | Text hard to scan, ambiguous roles, low contrast, color-only meaning | Inspect rendered line breaks and emphasis. Measure relevant foreground/background pairs in applicable states. |
| Components | Divergence from system patterns, controls that look interactive without behavior | Inspect the project component and exercise focus, input and feedback paths. |
| Motion and assets | Motion hiding feedback, media competing with the task, broken or misleading assets | Exercise reduced-motion settings. Verify that assets load and that representative media remains legible. |

Capture evidence before adjusting an existing interface. For each material finding, record the location, state and viewport, the observation, user impact, change and retest. Group findings that share one cause. Review accessibility blockers as soon as they surface.

Use actual screenshots for claims about appearance. Label fixtures and sample data. Treat aesthetic conventions as context-dependent choices and keep meaningful status labels, appropriate accents and useful repeated structures.

The diagnosis workflow was informed by the [unofficial Refactoring UI skill](https://github.com/edisonmbli/refactoring-ui-skill/blob/main/skills/refactoring-ui/SKILL.md). The originating book is [Refactoring UI](https://refactoringui.com/) by Adam Wathan and Steve Schoger.
