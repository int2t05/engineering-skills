---
name: architecture
description: Design or audit system boundaries and consequential technical decisions. Triggers on "system design", "架构设计".
---

# Architecture

## When to use

- Design or audit system boundaries and consequential technical decisions.

**Not for:** spec for behavior; codebase-design for existing module boundaries.

## Steps

1. Trace confirmed behavior and existing boundaries. Express consequential quality needs as [testable scenarios](references/nfr-checklist.md) with workload, conditions and an acceptance measure grounded in project evidence.

2. Compare the simplest viable design with credible alternatives. Read comparable implementations and primary documentation for consequential choices. Record transferable ideas, mismatch in scale or constraints, and missing evidence.

3. Draw only the views needed to review ownership, data and trust boundaries. Trace critical success and failure paths through them, including recovery and deployment or rollback where relevant.

4. Record consequential decisions and their costs in [ADRs](references/adr-template.md). Define the tests, measurements or rehearsals that would resolve material unknowns and prepare the agreed design for human review.

**Output:** Suggested paths, subject to [human audit](../../../references/human-audit.md): `docs/TECH.md`; optionally `docs/vX.Y/tech.md` and `docs/design/adr/NNNN-slug.md`.

## Verify

- Check that major decisions trace to a requirement, comparable evidence and a verification method. Check diagrams against ownership and flows, and label what was tested versus proposed.

## References

- [engineering-principles.md](../../../references/engineering-principles.md) — shared decision boundaries, scope and verification.
- [mermaid-diagrams.md](../../../references/mermaid-diagrams.md) — Mermaid syntax for architecture diagrams
- [references/tech-audit-guide.md](references/tech-audit-guide.md) — reference-first discipline, the audit→confirm→revise→mature lifecycle, and the TECH-doc AUD catalog with table formats
- [references/architecture-patterns.md](references/architecture-patterns.md) — pattern comparison (monolith, microservices, event-driven, CQRS, serverless)
- [references/database-selection.md](references/database-selection.md) — database types and decision matrix
- [System design](references/system-design.md) — C4 views, critical flows and a reviewable outline
- [references/error-resilience.md](references/error-resilience.md) — throw-vs-return, error propagation, retry/circuit-breaker, idempotency, fallback UX, error-to-message mapping
