# Microservices Glossary

A canonical list of terminology for our microservices interview preparation. Terms are added here only when you have demonstrated a clear understanding of them and can confidently explain them in an interview setting.

## Core Architecture

| Term | Definition |
|------|-----------|
| **Monolith** | A single, unified application where all functionality is packaged and deployed as one unit. One codebase, one database, one deployment artifact. |
| **Microservices** | An architectural style where an application is composed of small, independent services, each responsible for a single business capability, with its own database and deployment lifecycle. |
| **Distributed Monolith** | An anti-pattern where services are technically separate but tightly coupled in practice — requiring coordinated deployments and sharing databases, gaining the worst of both worlds. |
| **Service** | An independent, deployable unit of software that owns a specific business capability, its own data, and communicates with other services via well-defined interfaces (APIs or messages). |

## Communication

| Term | Definition |
|------|-----------|
| **Synchronous Communication** | A pattern where the caller sends a request and waits for a response before continuing. Tightly coupled; risk of cascading failures. Example: REST API call. |
| **Asynchronous Communication** | A pattern where the sender publishes a message/event and continues without waiting. Loosely coupled; resilient to downstream failures. Example: message queue. |
| **REST** | Representational State Transfer — the most common HTTP-based API style using standard methods (GET, POST, PUT, DELETE). Human-readable, widely supported. |
| **gRPC** | A high-performance remote procedure call framework using binary protocol. Faster than REST but harder to debug. Common for internal service-to-service calls. |
| **Message Queue** | A buffer that holds messages until a consumer processes them. One producer, one consumer per message. Examples: RabbitMQ, Amazon SQS. |
| **Event Stream** | A log of events where multiple consumers can read the same events independently. Example: Apache Kafka. |
| **Eventual Consistency** | A consistency model where updates propagate asynchronously — the system will become consistent over time, but there may be a delay. |
| **Dead-Letter Queue (DLQ)** | A special queue where messages that fail processing are sent for later inspection. Prevents message loss. |
| **Idempotent Operation** | An operation that produces the same result no matter how many times it's executed. Critical for handling duplicate messages in async systems. |

## Infrastructure

| Term | Definition |
|------|-----------|
| **API Gateway** | A single entry point that routes, authenticates, rate-limits, and transforms requests between clients and microservices. |
| **Reverse Proxy** | A server that forwards client requests to backend services. An API Gateway is a type of reverse proxy with additional capabilities. |
| **Service Registry** | A database that tracks which services are running and their network locations (IP + port). Updated via heartbeats. |
| **Service Discovery** | The mechanism by which services find and communicate with each other in a dynamic environment. |
| **Client-Side Discovery** | The calling service queries the registry directly and picks an instance to call. |
| **Server-Side Discovery** | A load balancer queries the registry and routes the request. The client is unaware of the registry. |
| **Health Check** | A periodic signal a service sends to the registry to say "I'm alive." Missing heartbeats = service removed from registry. |
| **Load Balancing** | Distributing incoming requests across multiple instances of a service to prevent any single instance from being overwhelmed. |

## Data & Consistency

| Term | Definition |
|------|-----------|
| **Database-per-Service** | Each microservice owns its own database. No other service may directly access it. |
| **ACID** | Atomicity, Consistency, Isolation, Durability — the guarantees of a traditional database transaction. Only works within a single database. |
| **BASE** | Basically Available, Soft state, Eventually consistent — the relaxed consistency model of distributed systems (vs. ACID). |
| **Saga Pattern** | A pattern for managing distributed transactions across multiple services using a sequence of local transactions with compensating actions on failure. |
| **Compensating Transaction** | An operation that undoes the effect of a previous step in a saga. Example: refund a payment if inventory reservation fails. |
| **Choreography-Based Saga** | Saga implementation where each service reacts to events from others. No central coordinator. |
| **Orchestration-Based Saga** | Saga implementation where a central orchestrator directs each service on what to do. |
| **CQRS** | Command Query Responsibility Segregation — separating the read model from the write model. |
| **Event Sourcing** | Storing all changes as a sequence of events rather than current state. State is derived by replaying events. |
| **Polyglot Persistence** | Using different database types across different services based on each service's specific needs. |

## Resilience

| Term | Definition |
|------|-----------|
| **Circuit Breaker** | A pattern that stops calls to a failing service after an error threshold is reached, returns fallbacks, and periodically tests for recovery. |
| **Retry Pattern** | Automatically retrying a failed operation, typically with exponential backoff and jitter. |
| **Exponential Backoff** | Progressively increasing the wait time between retries (1s, 2s, 4s, 8s...) to avoid overwhelming the failing service. |
| **Jitter** | Randomness added to retry timing to prevent synchronized retry storms from multiple clients. |
| **Bulkhead Pattern** | Isolating failures by partitioning resources (thread pools, connection pools) so one failure doesn't exhaust all resources. |
| **Timeout** | A maximum duration to wait for a response before considering the call failed. |
| **Fallback** | A degraded but functional response returned when a service is unavailable. |
| **Graceful Degradation** | The system continues operating with reduced functionality when components fail, rather than going fully down. |

## Observability

| Term | Definition |
|------|-----------|
| **Observability** | The ability to understand a system's internal state from its external outputs (metrics, logs, traces). |
| **Metrics** | Numerical measurements collected over time (CPU, request rate, error rate, latency). |
| **Logs** | Timestamped records of discrete events, ideally in structured (JSON) format. |
| **Distributed Tracing** | Following a single request across all services it touches, showing the complete path and timing. |
| **Trace / Span** | A trace is the complete request journey. A span is one operation within that journey. |
| **Trace ID** | A unique identifier that follows a request across all services for correlation. |
| **Four Golden Signals** | Latency, Traffic, Errors, Saturation — the four key metrics for monitoring a service. |
| **RED Method** | Rate, Errors, Duration — the three key metrics for each microservice. |
| **SLO / SLI / SLA** | Service Level Objective (target), Indicator (measurement), Agreement (contract). |
| **Error Budget** | The allowable amount of failure within an SLO, used to balance velocity vs stability. |
| **Structured Logging** | Logging in machine-parseable format (e.g., JSON) instead of plain text, enabling filtering and aggregation. |

## Security & Deployment

| Term | Definition |
|------|-----------|
| **JWT (JSON Web Token)** | A compact, self-contained token that securely transmits identity and claims between parties. Used for authentication and authorization. |
| **mTLS (Mutual TLS)** | Both client and server present certificates to verify each other's identity. Provides strong service-to-service authentication and encryption. |
| **Least Privilege** | A security principle where each service has only the minimum permissions it needs to function. |
| **Blue-Green Deployment** | Two identical environments. Deploy to the idle one, then switch traffic. Instant rollback. |
| **Canary Deployment** | Deploy to a small percentage of traffic first, monitor, then gradually increase. Limits blast radius. |
| **Feature Flag** | A configuration toggle that enables/disables a feature at runtime without redeploying code. |
| **CI/CD** | Continuous Integration (automatically build and test on every code change) and Continuous Deployment (automatically deploy to production). |
| **Container** | A lightweight, portable package of an application and its dependencies. Runs consistently across environments. |
| **Orchestration** | Automated management of containers — scheduling, scaling, healing, load balancing. Kubernetes is the standard. |
| **Service Mesh** | A dedicated infrastructure layer for service-to-service communication, handling security, observability, and resilience transparently. |
