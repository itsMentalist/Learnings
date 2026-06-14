# 0003 — API Gateway & Service Discovery

## Date
2026-06-13

## What I Learned
- **API Gateway** = single entry point for all client requests. Handles routing, auth, rate limiting, logging, aggregation, SSL termination.
- **Without a gateway:** clients must know every service address, auth is duplicated, no central rate limiting.
- **Gateway risks:** single point of failure, potential bottleneck, temptation to put business logic in it.
- **Service Discovery** = dynamic registry of where services are running. Essential because IPs change with scaling, deployments, failures.
- **Client-side discovery:** calling service queries registry directly.
- **Server-side discovery:** load balancer queries registry on behalf of the caller.
- **Health checks:** services send heartbeats to registry. Missing heartbeats = removed from registry.

## Key EM Questions to Ask
- "What happens if the API Gateway goes down?"
- "Are we putting business logic in the gateway?"
- "How do services discover each other when instances scale up/down?"
- "Do we have health checks and auto-registration?"

## Confidence Level
🟡 Just introduced — need to review.

## Open Questions
- How does the Saga pattern work for distributed transactions?
- What is the difference between an API Gateway and a Load Balancer?
- How do you handle data consistency across services?
