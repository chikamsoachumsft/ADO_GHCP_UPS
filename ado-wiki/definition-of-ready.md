# Definition of Ready — UPS Engineering

> A User Story is "Ready" for sprint planning when ALL of the following are true.

## Checklist

- [ ] **Title** is clear and follows naming convention: `[Team] - [Action] - [Context]`
- [ ] **Description** follows "As a... I want... So that..." format
- [ ] **Acceptance Criteria** are written in Given/When/Then with specific values (no "appropriate" or "reasonable")
- [ ] **Story Points** are assigned (Fibonacci: 1, 2, 3, 5, 8, 13)
- [ ] **Dependencies** are identified and linked (blocked-by relationships)
- [ ] **Area Path** is set to the owning team
- [ ] **Iteration** is set to the target sprint
- [ ] **No open questions** — all ambiguities resolved or documented as accepted assumptions
- [ ] **Security reviewed** — if story touches PII, payment, or auth, security requirements are explicit
- [ ] **Performance targets** — if story has latency/throughput implications, targets are stated
- [ ] **Testable** — QA can write test cases from the acceptance criteria alone
- [ ] **Small enough** — can be completed within one sprint (≤13 SP, ideally ≤8)

## Common Reasons a Story is NOT Ready

| Issue | Resolution |
|-------|-----------|
| Vague AC ("system should handle errors gracefully") | Specify: which errors, what response code, what customer sees |
| Missing integration details | Document: which API, what payload, what auth, what error codes |
| No performance target | Add: "API responds in <200ms p99 at 1000 req/sec" |
| Too large (>13 SP) | Split by dimension: channel, service type, region |
| Unclear scope | Add "In Scope" and "Out of Scope" sections |
