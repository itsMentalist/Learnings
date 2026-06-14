# 0004 — Database Patterns & Data Consistency

## Date
2026-06-13

## What I Learned
- **Database-per-service:** Each service owns its own DB. No direct access from other services — only through APIs.
- **Polyglot persistence:** Different services can use different DB types (SQL, NoSQL, Redis, etc.) based on their needs.
- **ACID vs BASE:** ACID = strong consistency in a single DB. BASE = eventual consistency across distributed services.
- **Saga pattern:** Manages distributed transactions via a sequence of local transactions + compensating actions on failure.
- **Choreography saga:** Services react to events. Decentralized. Simple for small flows.
- **Orchestration saga:** Central orchestrator directs the flow. Easier to track and debug.
- **CQRS:** Separates read model from write model. Each can be optimized and scaled independently.
- **Event Sourcing:** Store events, not current state. State = sum of all events. Full audit trail.

## Key EM Questions to Ask
- "What's our compensating action if this step in the saga fails?"
- "How do we handle the consistency gap between write and read models in CQRS?"
- "Are any services directly accessing another service's database?"
- "Do we have an audit trail for critical data changes?"

## DBA Background Advantage
- Already understand ACID, transactions, normalization — now learning the distributed equivalents.
- Can ask sharper questions about data consistency than most EMs.
- Understand the cost of eventual consistency from a data integrity perspective.

## Confidence Level
🟡 Just introduced — need to review.

## Open Questions
- How do you handle schema migrations in a database-per-service world?
- What is the Outbox pattern for reliable event publishing?
- How do you test sagas?
