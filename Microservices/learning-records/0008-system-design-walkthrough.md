# 0008 — System Design Walkthrough

## Date
2026-06-13

## What I Learned
- **Interview framework:** Requirements → High-Level Design → Deep Dive → Bottlenecks → Trade-offs
- **Always clarify requirements first** — scale, features, non-functional requirements
- **E-commerce walkthrough:** Product, Order, Payment, Inventory, Notification, Analytics services
- **All 12 patterns** from Lessons 1-7 appear in a single order flow
- **EM vs Architect:** Architects draw boxes. EMs discuss trade-offs, team implications, and operational cost.
- **Key phrase pattern:** "We'd use [pattern] — and as an EM, I'd want to know [team/process implication]"

## The 12 Patterns in One Flow
1. API Gateway — entry point
2. Service Discovery — services find each other
3. Database-per-Service — each owns its data
4. Saga Pattern — distributed transaction
5. Async Messaging — decouple non-critical path
6. Circuit Breaker — prevent cascades
7. Retry + Backoff — handle transient failures
8. Distributed Tracing — debug across services
9. SLOs/Error Budgets — measure reliability
10. JWT Auth — user identity
11. mTLS — service identity
12. Canary Deployment — safe rollouts

## Practice Prompts
- Design Uber (real-time location, matching)
- Design Twitter (feed generation, fan-out)
- Design URL shortener (simple, tests scaling)
- Design chat system (real-time messaging)

## Confidence Level
🟢 Ready to practice — need to rehearse the framework out loud.

## Next Steps
- Practice 2-3 system design prompts using the framework
- Review glossary before interviews
- Do the quizzes on each lesson to identify weak spots
