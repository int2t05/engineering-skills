# Architecture Decision Record

An architecture decision record (ADR) preserves the reasoning behind a significant choice. Use the team’s location and numbering convention. Keep the record proportional to the decision and link the accepted successor if the design changes.

| Field | What it records |
|---|---|
| Title and status | The decision and its current status, such as proposed, accepted or superseded. |
| Context | The task, constraints, scenario and decision owner. |
| Alternatives | The simplest credible option and feasible variants compared under the same workload and constraints. |
| Decision and consequences | The choice, accepted costs, failure modes and reversibility. |
| Evidence and follow-up | Comparable implementation and official documentation as applicable, local measurements or missing evidence, verification and revisit conditions. |

Example of an explicitly provisional decision. An internal importer with one shared dataset could commit new versions in one process or publish through a separate worker. Compare behavior when an import is interrupted and quantify recovery time before choosing the operational boundary.

The status, context, decision and consequence fields follow [Michael Nygard’s ADR format](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).
