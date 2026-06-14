# 0006 — Observability & Monitoring

## Date
2026-06-13

## What I Learned
- **Three pillars:** Metrics (numerical measurements), Logs (event records), Traces (request journeys across services).
- **Four Golden Signals:** Latency, Traffic, Errors, Saturation.
- **RED Method:** Rate, Errors, Duration — the three key metrics per microservice.
- **Distributed Tracing:** Trace ID follows a request across all services. Spans form a tree showing where time was spent.
- **Structured logging:** JSON format, machine-parseable, enables filtering and aggregation.
- **Alert on symptoms, not causes:** "Checkout success rate dropped" not "CPU is high."
- **SLO/SLI/SLA:** Indicator (measurement), Objective (target), Agreement (contract).
- **Error Budget:** Allowable failure within SLO. Drives velocity vs stability trade-off.

## Key EM Questions to Ask
- "What are our SLOs for critical user journeys?"
- "How do we handle error budget exhaustion?"
- "What's our mean time to detection? Mean time to resolution?"
- "Are our alerts actionable, or do we have alert fatigue?"

## Confidence Level
🟡 Just introduced — need to review.

## Open Questions
- How do you implement distributed tracing without adding too much overhead?
- What's the difference between observability and monitoring?
- How do you set SLOs for the first time?
