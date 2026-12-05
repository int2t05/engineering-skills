# State Design

List the states that the target flow can reach and what moves it between them. For each, specify what a person sees, which actions remain possible and how the interface recovers.

| State | Design and test |
|---|---|
| Waiting | Keep layout stable. Use placeholders for predictable structure or progress when measurable. Where a background action continues, explain how its result will be surfaced. |
| Empty | Distinguish first use from a filter or search with no matches. Offer the applicable next action. Handle permission explicitly when disclosure is appropriate. |
| Error | State the known cause in plain language and give a recovery path. Preserve eligible input. For field errors, locate them near the field and consider a linked summary for multi-field forms. |
| Partial or stale | Keep independent content usable and communicate any age or uncertainty that changes decisions. Locate retry at the failed part when recovery is local. |
| Success | Confirm the completed action when the result is otherwise unclear. Exercise any follow-up or undo action. |
| Controls | Check focus, disabled or read-only behavior, selection, and any pending state for repeated submissions. |

Check where focus goes after an error, modal close or route change. Check which status changes need to be announced without moving focus. Verify every applicable transition in the running interface.

See the [GOV.UK form error summary](https://design-system.service.gov.uk/components/error-summary/), [WCAG status messages](https://www.w3.org/TR/WCAG22/#status-messages) and [ARIA widget patterns](https://www.w3.org/WAI/ARIA/apg/patterns/).
