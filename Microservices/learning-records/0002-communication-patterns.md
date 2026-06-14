# 0002 — Communication Patterns

## Date
2026-06-13

## What I Learned
- **Synchronous (REST/gRPC):** Service A calls Service B and waits. Simple, but creates tight coupling and cascade risk.
- **Asynchronous (Queue/Stream):** Service A publishes a message and moves on. Resilient, but harder to debug and eventual consistency.
- Real-world architectures use **both** — the art is knowing which to use where.
- Key risk: **synchronous chains** (A→B→C→D) where one failure cascades.
- Key risk: **fire-and-forget** — async without monitoring leads to lost/duplicate messages.
- Important mechanisms: dead-letter queues, idempotent consumers, retry logic.

## Key EM Questions to Ask
- "What's the longest synchronous call chain in our system?"
- "How do we monitor our message queues?"
- "Do we have dead-letter queues for failed messages?"
- "How do we handle duplicate messages?"

## Confidence Level
🟡 Just introduced — need to review before interview.

## Open Questions
- What is the Saga pattern for managing transactions across services?
- How does an API Gateway fit into this picture?
- What is "idempotency" in more detail?
