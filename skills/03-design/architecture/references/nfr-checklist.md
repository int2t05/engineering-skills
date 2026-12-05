# Quality Attribute Scenarios

Turn non-functional requirements into scenarios that can distinguish candidate architectures. Adapt the [SEI quality attribute scenario approach](https://sei.cmu.edu/library/applicability-of-general-scenarios-to-the-architecture-tradeoff-analysis-method/) to the size and risk of the decision.

Describe **source**, **trigger**, **operating conditions**, **affected part**, **expected response** and **measurable acceptance**. Record who owns the requirement and where the threshold came from. Label measured baselines, confirmed targets, estimates and unknowns. Where a target is unknown, name what evidence or decision will settle it.

| Quality concern | Specify and verify |
|---|---|
| Performance and capacity | Workload shape, data size, concurrency, percentile/window and measurement boundary. Measure with representative traffic. |
| Availability and recovery | User-facing indicator and window, dependency failure, degraded behavior, recovery time and permitted data loss if relevant. Rehearse restore or failover where the decision depends on it. |
| Security and privacy | Actor, protected data or operation, trust boundary, permitted behavior and audit/deletion obligations. Exercise representative authorized and denied paths. |
| Correctness and integrity | Invariants and ownership, behavior on timeout, duplicate delivery, late events and interruption. Test replay and reconciliation. |
| Modifiability and operations | Expected change or incident, affected teams and components, deployment/rollback steps and operator effort. Trace a change or rehearse the runbook. |
| Cost | Demand assumptions, unit cost, budget boundary and sensitivity to growth or provider charges. Keep estimates distinct from observed spend. |

Example shape. When an upstream import times out during a scheduled run, keep the prior complete dataset queryable and alert the operator. An acceptance test interrupts the import before publication, checks that readers still see the prior version and verifies the alert against an agreed time window.

For availability and latency targets, see [Google SRE’s guide to implementing service level objectives](https://sre.google/workbook/implementing-slos/).
