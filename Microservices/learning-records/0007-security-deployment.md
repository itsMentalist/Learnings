# 0007 — Security & Deployment Patterns

## Date
2026-06-13

## What I Learned
- **JWT:** Token-based auth. Carries user identity and claims. Stateless. Can't be easily revoked.
- **mTLS:** Certificate-based mutual authentication. Strongest service-to-service security. Complex cert management.
- **Least Privilege:** Each service gets only the permissions it needs. Limits blast radius.
- **Blue-Green:** Two environments, instant rollback. Requires 2x infrastructure.
- **Canary:** Gradual rollout (5% → 25% → 100%). Limits blast radius. Needs good monitoring.
- **Feature Flags:** Decouple deployment from release. Enable/disable at runtime.
- **CI/CD:** Each service has its own pipeline. Build → Test → Security Scan → Deploy.
- **Containers (Docker):** Package app + dependencies. Run consistently anywhere.
- **Kubernetes:** Orchestrates containers — scheduling, scaling, self-healing.
- **Service Mesh:** Handles mTLS, retries, observability transparently.

## Key EM Questions to Ask
- "What's our deployment strategy — canary or blue-green?"
- "How do we handle rollbacks?"
- "What's our security review process for new services?"
- "How do we manage secrets and certificates?"
- "Do we apply least privilege? When was the last permission audit?"

## Confidence Level
🟡 Just introduced — need to review.

## Open Questions
- How do you handle database migrations during blue-green deployments?
- What's the difference between a service mesh and an API Gateway?
- How do you manage secrets (API keys, DB passwords) in a microservices environment?
