---
name: frontend-design
description: Design or improve an interface and validate its rendered behavior. Triggers on "frontend", "组件设计".
---

# Frontend Design

## When to use

- Design or improve an interface and validate its rendered behavior.

**Not for:** image-to-code for reference fidelity; design-research for existing visuals.

## Steps

**Let layout carry meaning before adding explanatory copy.** Make grouping, order, relationships and emphasis visible through placement, alignment, spacing and scale. Keep wording that supports decisions, actions, navigation and accessibility.

1. Identify the user task, supported surfaces and existing components. For new work, inspect comparable products or design systems and state what applies. For refinement, capture the starting render and reproduce the reported problem.

2. Rank content and actions, then choose layout, typography, spacing and semantic roles. Use [visual review](references/anti-tells.md) to diagnose hierarchy and interaction problems before changing the styling.

3. Define reachable states, responsive transitions and accessible interactions. Trace native Apple work to the relevant HIG topic and use the project’s tokens and components where they fit.

4. Implement within scope, then inspect the running interface with representative content across the target widths and states. Exercise keyboard, focus and core interactions where applicable. Record missing evidence.

**Output:** Suggested paths, subject to [human audit](../../../references/human-audit.md): `docs/design/DESIGN.md`, `docs/design/frontend-audit.md` or `docs/research/ux-research.md` only for corresponding requested work.

## Verify

- Inspect wide and narrow renders. Temporarily hide copy that only repeats the structure and check whether relationships and the next action still read clearly. Preserve essential text, accessible names and meaningful reading order.
- Verify the core task and recovery path in the running interface when available. Compare matching before-and-after renders for refinements and identify automated, manual and unavailable checks.

## References

- [Engineering principles](../../../references/engineering-principles.md)
- [Shared design principles](../../../references/design-principles.md)
- [Apple HIG](references/apple-hig.md) and [Material Design](references/material-design.md) for platform and design-system guidance.
- [Design foundations](references/design-foundations.md), [brief inference](references/brief-inference.md) and [visual direction](references/visual-direction.md) for layout decisions. See [styles](references/styles.md), [font pairings](references/font-pairings.md) and [palettes](references/palettes.md) for optional exploration.
- [UX guidelines](references/ux-guidelines.md) and [UX research](references/ux-research.md) for evaluation.
- [State design](references/state-design.md), [state management](references/state-management.md) and [motion](references/motion-system.md) for interaction.
- [Design tokens](references/design-tokens.md), [component anatomy](references/component-anatomy.md) and [design system audit](references/design-system-audit.md) for system work.
- [Product icon](../../../references/product-icon.md) for visual marks and favicon checks.
