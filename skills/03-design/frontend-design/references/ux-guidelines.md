# UX Interaction Review

Pick the cases a user can reach in the critical flow. Use representative content and keep the project’s supported inputs, browsers and platforms in view.

| Review | Exercise and expected behavior |
|---|---|
| Navigation and focus | Reach the main action from the entry point using the relevant input modes. Check focus order, sticky UI overlap, modal escape and focus return. |
| Controls | Check accessible names, state and selection. For web target sizing, use [WCAG 2.2 criterion 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html), including its spacing and exceptions. Check the platform guidance for native controls. |
| Forms | Submit with a missing and an invalid value. Confirm labels persist and that errors identify the field and recovery action. For long forms, test any error summary and focus transfer. |
| Feedback and recovery | Exercise applicable pending, failed, empty and success states. Confirm progress is honest, eligible input survives, duplicates are prevented where appropriate, and status announcements work. See [state design](state-design.md). |
| Adaptive layout | Try narrow and wide layouts, long or localized text and zoom or larger text. Check that content and actions remain usable where layout changes. |
| Motion | Exercise the intended transition and reduced-motion settings. Keep essential feedback available. |
| Data and charts | Verify units and labels, provide alternative access to detail as needed, and check whether series or states are distinguishable without color alone. |
| Rendering | Load realistic content and media. Check layout stability and measure performance when the change touches it. |

For a custom browser widget, consult [ARIA widget patterns](https://www.w3.org/WAI/ARIA/apg/patterns/) and exercise the documented keyboard model. Use [Nielsen Norman Group’s usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) to identify possible friction. Report an expert heuristic finding separately from observed user testing.
