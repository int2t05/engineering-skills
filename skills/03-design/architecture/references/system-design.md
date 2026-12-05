# System Design

## Views and scope

Use the [C4 model](https://c4model.com/diagrams) to select useful views. System context shows actors and neighboring systems. A container view shows running applications and data stores. Add a component view when a significant internal boundary needs discussion. Add a dynamic or deployment view when behavior during a critical flow or runtime isolation matters. Label relationships with direction and purpose, and make trust and ownership boundaries explicit.

## Reviewable design outline

| Section | Evidence or decision to record |
|---|---|
| Purpose and constraints | Confirmed behavior, operating context, workload and known unknowns. Link to the authoritative requirements. |
| Quality and acceptance | Relevant [quality attribute scenarios](nfr-checklist.md), baseline, target source and how the result will be observed. |
| Boundaries | Responsibility, data owner, contracts, invariants and deployment unit. Map diagrams to actual or proposed components. |
| Critical flows | Normal path and the important failure modes, including timeouts, retries, degraded behavior and operator recovery where applicable. |
| Decisions | Compare the simplest viable option with credible alternatives. Record adoption conditions, consequences and verification in an [ADR](adr-template.md) for durable decisions. |
| Delivery and operations | Migration, compatibility, rollback, monitoring, cost assumptions and evidence required before committing to hard-to-reverse changes. |

For an existing system, trace at least the critical entry point to the data owner and identify which boundary is observed in source or runtime. For a proposal, mark estimates and give the experiment, test or rehearsal needed to resolve the consequential unknown.
