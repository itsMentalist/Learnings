# 0005 — Fault Tolerance & Resilience

## Date
2026-06-13

## What I Learned
- **Circuit Breaker:** Stops calling a failing service after error threshold. States: CLOSED (normal) → OPEN (failing, return fallback) → HALF-OPEN (testing recovery).
- **Retry with Exponential Backoff:** Wait progressively longer between retries (1s, 2s, 4s...). Prevents overwhelming the failing service.
- **Jitter:** Randomness added to retry timing to prevent synchronized retry storms (thundering herd).
- **Bulkhead:** Isolates failures by partitioning resources (thread pools, connection pools). One failure can't exhaust all resources.
- **Timeout:** Every service call should have a max wait time. Based on caller's needs, not callee's capabilities.
- **Fallback:** Degraded but functional response when a service is unavailable.
- **Graceful Degradation:** System stays up with reduced functionality rather than going fully down.

## Key EM Questions to Ask
- "What's our circuit breaker configuration — what error threshold trips it?"
- "What's the fallback when a critical service goes down?"
- "Do we have proper timeouts on all inter-service calls?"
- "How do we handle transient failures — do we have retry with backoff?"

## EM On-Call Impact
- Well-implemented resilience patterns = fewer 3 AM pages
- Circuit breakers with good fallbacks = degraded experience, not outage
- Proper timeouts = no cascading resource exhaustion

## Confidence Level
🟡 Just introduced — need to review.

## Open Questions
- How do you monitor and alert on circuit breaker trips?
- What's the difference between a timeout and a deadline?
- How do you test resilience patterns?
