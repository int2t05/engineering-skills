# Design Principles

Use these principles to design and review the user’s task, interface and visual evidence.

## Task and hierarchy

Let layout carry meaning first. Use position, grouping, alignment, spacing and visual hierarchy to show what belongs together, what comes next and what matters most. Remove headings, badges and explanations that merely narrate a relationship the layout already makes clear. Keep the text and semantics people need to identify actions, understand content, navigate and recover.

Start with the task a person needs to complete and the information or action they need next. Rank the content and competing actions before choosing visual treatments. Use size, weight, contrast, alignment and proximity to make the order clear. Check that the hierarchy still reads without the accent color and with representative content.

## Platform and system

Use the project’s patterns, components and semantic tokens for recurring roles. Extend them when a concrete interaction or visual need calls for it. On Apple platforms, check the Human Interface Guidelines (HIG) for the specific platform and input mode. On the web, use browser semantics and responsive behavior. Pattern libraries provide examples to adapt to the task and audience.

## Interaction and recovery

Cover the reachable waiting, empty, error and partial states, including recovery and retention of user input. Match progress feedback to what the system actually knows. Make actions and state visible at the point of use, and add disclosure when it helps users manage complexity.

## Accessibility and adaptation

Use [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/) as the default web design target and record the project’s applicable requirements. Use the [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) for custom web widgets and current platform guidance for native apps. Check semantics, contrast, keyboard and focus behavior, text resizing or reflow, and relevant target sizes. Test dimensions at which the content or interaction changes. Automated scores and screenshots each cover a subset of accessibility.

## Evidence

Compare renders under equivalent content, state and viewport conditions. For interactions, exercise the user journey. Record what the evidence shows and mark visual, interaction or assistive-technology checks that could not run.
