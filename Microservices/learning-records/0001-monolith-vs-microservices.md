# 0001 — Monolith vs. Microservices

## Date
2026-06-13

## What I Learned
- A **monolith** is a single unified application — one codebase, one database, one deployment. Simple to start, hard to scale.
- **Microservices** break the app into small independent services, each with its own database and deployment. Complex to operate, but enable team autonomy and independent scaling.
- The golden rule: **Start with a monolith. Extract microservices when you have a proven reason.**
- The #1 anti-pattern is starting with microservices prematurely ("distributed monolith" / "nanoservice trap").

## Key Interview Insight
As an EM, the interviewer wants to see that you understand **trade-offs**, not just definitions. The strong answer is never "microservices are better" — it's "it depends on team size, domain complexity, and operational maturity."

## Confidence Level
� Solid on monolith vs. microservices trade-offs. Understand distributed monolith as an anti-pattern.

## Open Questions
- How do you identify the right boundaries for extracting a service from a monolith?
- What does "operational maturity" look like in practice?

## Follow-up: Distributed Monolith
- A distributed monolith is when services are technically separate but tightly coupled (shared DB, coupled deployments, cascading failures).
- As an EM, spot it when teams say "we have to deploy everything together" or "one change breaks three services."
- Fix: clearer boundaries, database-per-service, async communication.
