# Microservices Crash Course (Interview Tomorrow)

Zero knowledge to interview-ready in one evening. Each answer has a **short answer** (say this first), an explanation with an analogy, and sometimes an **interview tip**. Read top to bottom once (about 2 hours, see "Tonight's plan" at the end), then say the short answers out loud. For depth, see the [full Microservices guide](./).


**Contents:** [0. The 60-second story (memorise this)](#0-the-60-second-story-memorise-this) · [1. Basics (asked in almost every interview)](#1-basics-asked-in-almost-every-interview) · [2. Communication (the other big topic)](#2-communication-the-other-big-topic) · [3. Data & consistency](#3-data--consistency) · [4. Security & Auth (asked in almost every microservices interview)](#4-security--auth-asked-in-almost-every-microservices-interview) · [5. Resilience (what happens when things break)](#5-resilience-what-happens-when-things-break) · [6. Operations: deploy & observe](#6-operations-deploy--observe) · [7. Likely "scenario" questions](#7-likely-scenario-questions) · [8. Words you must be able to explain in one line](#8-words-you-must-be-able-to-explain-in-one-line) · [9. Interview tactics (last-minute)](#9-interview-tactics-last-minute) · [10. Tonight's plan (about 2 hours)](#10-tonights-plan-about-2-hours)

---

## 0. The 60-second story (memorise this)

> "A monolith is one big application where everything — users, orders, payments — is built and deployed together. Microservices split it into small independent services, each owning one business job and its own database. They talk over APIs (synchronous, like REST/gRPC) or through messages/events (asynchronous, like Kafka). The benefit is that teams can build, deploy and scale each service independently. The cost is complexity: network failures, data consistency, security and monitoring all become harder. So we add an API gateway, authentication with JWT/OAuth, resilience patterns like retries and circuit breakers, and observability with logs, metrics and traces."

**Running analogy for everything: a restaurant.**
Monolith = one giant kitchen where one cook does everything. Microservices = food court with specialised stalls (pizza, juice, billing). Waiters = APIs. Order tickets on a spike = message queue. Security guard at the door = API gateway/auth.

---

## 1. Basics (asked in almost every interview)

### 1.1 What is a monolith?

**Short answer:** One application, one codebase, one deployment, usually one database. All features live together.

**Explanation:**

**Analogy:** One giant kitchen doing everything.  
**Pros:** simple to build, test, debug and deploy at the start. **Cons:** one small change = redeploy everything; one bug can crash all; hard to scale just one part; big teams step on each other.

---

### 1.2 What are microservices?

**Short answer:** An architecture where the app is a set of small, independent services. Each does one business capability (Orders, Payments, Users), has its own code, its own deployment, and its own database, and they communicate over the network.

**Explanation:**

**Example:** In a big online store (think Amazon), Cart, Search, Payment, Recommendations and Shipping would each be a separate service.

---

### 1.3 Why do we need microservices?

**Short answer:** Microservices let teams deploy, scale and fix parts of a system independently, so one change or one crash doesn't hit everything.

**Explanation:**

1. **Independent deployment** — the payments team ships without waiting for anyone.
2. **Independent scaling** — on a sale day, scale only Checkout, not everything.
3. **Fault isolation** — Recommendations crashes, but users can still buy.
4. **Team autonomy** — small teams own services end to end.
5. **Technology freedom** — Java for one service, Go or Python for another.

**Analogy:** A food-court stall can close or renovate without shutting the whole mall.

**Interview tip:** Most common question.

---

### 1.4 When should you NOT use microservices?

**Short answer:** Skip microservices when you have a small team, an early product, unclear domain boundaries or little DevOps skill; start with a modular monolith.

**Explanation:**

Small team, early-stage product, unclear domain boundaries, no DevOps/monitoring/CI-CD skills. Start with a **modular monolith** and split later when real pain appears.

**Interview tip:** Shows maturity — interviewers love this. Say it like this: "Microservices solve organisational and scaling problems, not coding problems. If you don't have those problems, you only get the costs."

---

### 1.5 Monolith vs Microservices — quick table

**Short answer:** A monolith is one simple unit; microservices are many independent units with more moving parts. The table shows the trade-off.

**Explanation:**

| | Monolith | Microservices |
|---|---|---|
| Deploy | all together | each service alone |
| Scale | whole app | per service |
| Database | one shared | one per service |
| Failure | can take down everything | mostly contained |
| Complexity | in the code | in the network/ops |
| Best for | small team, early stage | big teams, large scale |

---

### 1.6 What are the disadvantages / challenges of microservices?

**Short answer:** Network calls fail and are slow; distributed transactions are hard; data consistency becomes "eventual"; debugging across services is hard; many things to deploy and monitor; versioning of APIs; higher infra cost; needs strong DevOps.

---

### 1.7 How big should a microservice be?

**Short answer:** Size a service by business capability, not lines of code: one clear job that one small team can own.

**Explanation:**

Not measured in lines of code. Size it by **business capability / bounded context**: one service = one clear responsibility that one small team (the "two-pizza team") can own. Too big = mini-monolith; too small ("nano-services") = chaos.

---

### 1.8 What is a bounded context (DDD)?

**Short answer:** Each service has its own clear boundary where words have one meaning. "Customer" in Billing (has card, invoices) is different from "Customer" in Support (has tickets). Each context gets its own model and service.

---

### 1.9 What is "database per service" and why?

**Short answer:** Each service owns its own data, and others reach it only through its API, so services stay loosely coupled.

**Explanation:**

Each service owns its data, and nobody else touches its database directly; others must use its API. This keeps services loosely coupled. If two services share a DB, they become tightly coupled (you can't change one without breaking the other). This is the most common road to a **distributed monolith**.

---

## 2. Communication (the other big topic)

### 2.1 How do microservices talk to each other?

**Short answer:** Two ways: synchronous (the caller waits for the reply: REST, gRPC) or asynchronous (send a message and move on: Kafka, RabbitMQ).

**Explanation:**

Two styles:
- **Synchronous** — caller waits for the answer. REST (HTTP+JSON), gRPC, GraphQL.
- **Asynchronous** — caller sends a message and moves on. Kafka, RabbitMQ, AWS SQS/SNS.

---

### 2.2 Synchronous vs asynchronous — when to use which?

**Short answer:** Use sync when you need the answer right now; use async when the work can happen later or many services need to react.

**Explanation:**

- **Sync:** you need the answer now (e.g., "is this user's card valid?", "show product details").
- **Async:** work can happen later or many services must react (e.g., "order placed" → send email, update stock, create invoice).

**Analogy:** Sync = phone call (both on the line). Async = WhatsApp message/leave a note (reply later).

---

### 2.3 REST vs gRPC — which and when?

**Short answer:** REST for simple, public, browser-friendly APIs; gRPC for fast, strict, internal service-to-service calls.

**Explanation:**

- **REST:** JSON over HTTP; simple, human-readable, works everywhere (browsers, public APIs).
- **gRPC:** binary Protocol Buffers over HTTP/2; faster, smaller, strict contract, supports streaming. Best for **internal service-to-service** calls.

**Industry practice:** REST/GraphQL at the edge for clients, gRPC or messaging between internal services.

---

### 2.4 What is an API Gateway?

**Short answer:** The single front door for all clients. It routes requests to the right service and also handles cross-cutting jobs: authentication, rate limiting, HTTPS (TLS/SSL) termination, logging, caching.

**Explanation:**

**Analogy:** Reception desk of a big office — checks ID, tells you which floor to go to.  
**Tools:** Kong, NGINX, AWS API Gateway, Spring Cloud Gateway, Envoy.

---

### 2.5 What is service discovery?

**Short answer:** A live phone book of running services, so one service can find another by name even when IP addresses keep changing.

**Explanation:**

Services start/stop and change IPs constantly (containers). A registry keeps a live "phone book" so Service A can find Service B by name. In Kubernetes this is built in (DNS names like `payment-service`). Older style: Eureka, Consul.

---

### 2.6 What is a load balancer?

**Short answer:** Spreads incoming requests across multiple copies of a service so none is overloaded, and skips unhealthy copies.

**Explanation:**

**Analogy:** Supermarket manager directing customers to the shortest billing queue.

---

### 2.7 What is a message queue / Kafka? Why use it?

**Short answer:** A message broker sits between services so sender and receiver don't need to be up at the same time; Kafka keeps an event log that many consumers can read and replay.

**Explanation:**

A **message broker** sits in the middle: producers put messages in, consumers take them out later. Benefits: decoupling (sender doesn't need receiver to be up), handles traffic spikes (buffer), retry-able.
**Kafka:** a distributed, durable log of events split into **topics** and **partitions**; many consumers (in **consumer groups**) read independently at their own pace. Messages are not deleted when read; they are kept for a set time, so consumers can re-read (replay) them. Used for high-throughput event streaming.
**RabbitMQ/SQS:** classic queues — a message is processed by one worker, then removed.

---

### 2.8 What is event-driven architecture?

**Short answer:** Services announce facts like 'OrderPlaced', and interested services react, instead of calling each other directly.

**Explanation:**

Services announce facts ("OrderPlaced") instead of calling others directly. Interested services subscribe and react. Easy to add new features (just add a new subscriber), but harder to trace and debug.

---

### 2.9 What is idempotency? (Frequently asked, very important)

**Short answer:** Doing the same request many times gives the same result as doing it once.

**Explanation:**

**Why:** networks fail and retries happen; you must not charge a customer twice.  
**Example:** Client sends a unique **idempotency key** with a payment request. Server stores it; if the same key arrives again, it returns the earlier result instead of charging again. (Stripe does this.)  
**Analogy:** Pressing a lift button 5 times still calls the lift once.

---

## 3. Data & consistency

### 3.1 How do you handle a transaction that spans multiple services? (Saga)

**Short answer:** Use a Saga: a chain of local transactions, with compensating actions to undo earlier steps if a later one fails.

**Explanation:**

No single database transaction across services. Use the **Saga pattern**: a chain of local transactions; if a step fails, run **compensating actions** to undo previous steps.
**Example — order:** Create order → Reserve stock → Charge payment. If payment fails → release stock → cancel order.
Two styles: **Choreography** (services react to each other's events) and **Orchestration** (a central coordinator tells each step what to do).
**Why not 2PC (two-phase commit)?** Slow, locks resources, doesn't scale well.

---

### 3.2 What is eventual consistency?

**Short answer:** Data across services won't be identical instantly, but will become consistent after a short time.

**Explanation:**

**Analogy:** You pay a friend by UPI: your app says "paid" at once, but their balance and SMS update a few seconds later. For that short gap the two sides disagree, then they match.

---

### 3.3 What is the CAP theorem?

**Short answer:** In a distributed system, during a network partition you must choose between **Consistency** (everyone sees the same latest data) and **Availability** (system always answers).

**Explanation:**

You can't have both during a partition. Banking leans to consistency; social-media feeds lean to availability.

---

### 3.4 What is the Outbox pattern?

**Short answer:** Save the event in an outbox table in the same database transaction as the data, then publish it from there, so no event is lost.

**Explanation:**

Problem: you save to the DB *and* publish an event; one can succeed and the other fail. Solution: in the same DB transaction, save the event in an "outbox" table; a separate process reads it and publishes to Kafka. This guarantees no lost events. The same event may sometimes be published twice, so consumers must be idempotent (see 2.9).

**Interview tip:** Bonus — impresses interviewers.

---

### 3.5 What is CQRS?

**Short answer:** Separate the model for writing data (commands) from the model for reading data (queries), so each can be optimised and scaled independently.

**Explanation:**

Often used with event sourcing.

**Interview tip:** Bonus.

---

## 4. Security & Auth (asked in almost every microservices interview)

### 4.1 Authentication vs Authorization

**Short answer:** Authentication proves who you are; authorization decides what you are allowed to do.

**Explanation:**

- **Authentication (AuthN):** *Who are you?* (login)
- **Authorization (AuthZ):** *What are you allowed to do?* (permissions/roles)

**Analogy:** Airport — passport check = authentication; boarding pass decides which plane/seat = authorization.

---

### 4.2 What is a JWT?

**Short answer:** A JWT is a signed token holding the user's identity and roles that any service can verify without calling the login server.

**Explanation:**

**JSON Web Token** — a signed token with three parts: `header.payload.signature`. Payload holds claims like user id, roles, expiry. The server signs it; any service can **verify the signature without calling the login server** (stateless). Short expiry (e.g., 15 min).
**Warning to mention:** a normal JWT is *signed*, not encrypted: nobody can change it without being detected, but anyone who holds it can read it. So never put secrets in it. Revoking a JWT before expiry is hard, so use short expiry + refresh tokens.

---

### 4.3 How does authentication work across microservices?

**Short answer:** Log in once, get a signed token, let the gateway check it at the edge, and let every service check permissions itself.

**Explanation:**

**Flow:**
1. User logs in to the **Auth service / Identity Provider** (Keycloak, Auth0, Okta, Cognito).
2. It returns an **access token (JWT)** and a **refresh token**.
3. Client sends `Authorization: Bearer <token>` with each request.
4. The **API Gateway** validates the token (signature, expiry) and rejects bad ones.
5. Gateway forwards the request (with the token/user info) to services.
6. Each service still checks **authorization** (does this user's role allow this action?).

**Interview tip:** THE key question. Say it like this: "Authenticate once at the edge, authorize in each service, and don't trust the network."

---

### 4.4 What is OAuth 2.0 and OpenID Connect?

**Short answer:** OAuth 2.0 lets an app act on your behalf without your password (permissions); OpenID Connect adds login (who you are) on top.

**Explanation:**

- **OAuth 2.0:** a standard for **delegated access** — "let this app access my data without sharing my password" (e.g., a photo-printing app asking permission to read your Google Photos). It is about **authorization** (permissions), not login. Issues access tokens.
- **OpenID Connect (OIDC):** a layer on top of OAuth that adds **identity/login** (who the user is, via an ID token). "Login with Google" is OIDC.

**Common flows:** Authorization Code + PKCE (web/mobile users), Client Credentials (service-to-service, no user).

---

### 4.5 How do services securely talk to each other?

**Short answer:** Use mutual TLS or service tokens so each service proves its identity, and trust nothing just because it is inside the network.

**Explanation:**

- **mTLS** (mutual TLS): both sides present certificates, so both prove their identity and traffic is encrypted. Usually automated by a **service mesh** (Istio/Linkerd).
- Or pass a JWT / use service accounts with **client-credentials** tokens.
- Follow **zero trust**: don't trust a call just because it's inside the network.

---

### 4.6 How do you protect the system generally?

**Short answer:** Combine HTTPS, rate limiting, input validation, secrets in a vault, least privilege, dependency scanning and audit logs.

**Explanation:**

HTTPS everywhere; rate limiting and throttling at the gateway; input validation; secrets in a vault (HashiCorp Vault, AWS Secrets Manager) — never in code/Git; least-privilege roles; scan dependencies/images; audit logs; WAF against attacks (OWASP Top 10).

---

## 5. Resilience (what happens when things break)

### 5.1 What is a circuit breaker?

**Short answer:** If a downstream service keeps failing, stop calling it for a while and return a fallback quickly, instead of waiting and piling up requests.

**Explanation:**

**States:** Closed (normal) → Open (failing, calls blocked) → Half-open (let a few test calls through) → Closed again if they succeed, or back to Open if they fail.
**Analogy:** Electrical fuse/MCB — trips to protect the house.  
**Tools:** Resilience4j (Hystrix is old), Istio.

---

### 5.2 Retries, timeouts, backoff

**Short answer:** Set timeouts, retry only safe (idempotent) calls, and space retries out with exponential backoff plus jitter.

**Explanation:**

- **Timeout:** never wait forever.
- **Retry:** try again for temporary failures, with **exponential backoff + jitter** (wait 1s, 2s, 4s… with random variation) so thousands of clients don't hammer a recovering service together ("retry storm").
- Only retry **idempotent** operations.

---

### 5.3 What is the bulkhead pattern?

**Short answer:** Isolate resources (thread pools/connection pools) per dependency so one slow dependency can't exhaust everything.

**Explanation:**

**Analogy:** Ship compartments — one leaks, the ship doesn't sink.

---

### 5.4 What is a cascading failure?

**Short answer:** One slow service makes its callers wait and pile up, until the whole chain goes down.

**Explanation:**

Service C is slow → B waits and piles up → A waits and piles up → everything is down. Prevent with timeouts, circuit breakers, bulkheads, rate limits and fallbacks.

---

### 5.5 What is rate limiting?

**Short answer:** Cap how many requests a client can send per time window (e.g., 100/min) to protect services from abuse and overload.

**Explanation:**

Algorithms: token bucket, sliding window. Commonly done at the gateway (return HTTP 429).

---

## 6. Operations: deploy & observe

### 6.1 Why Docker and Kubernetes?

**Short answer:** Docker packages a service so it runs the same everywhere; Kubernetes runs and manages many such containers.

**Explanation:**

- **Docker:** packages a service + dependencies into a container so it runs the same everywhere. *Analogy:* shipping container.
- **Kubernetes (K8s):** runs and manages lots of containers — auto-restart on crash, scaling, rolling updates, service discovery, load balancing. *Analogy:* the airport control tower.

---

### 6.2 Deployment strategies?

**Short answer:** Roll out gradually (rolling), switch environments at once (blue-green), or test on a small slice of traffic first (canary).

**Explanation:**

- **Rolling:** replace old instances gradually.
- **Blue-green:** two environments; switch traffic from old (blue) to new (green) instantly; easy rollback.
- **Canary:** send 5% of traffic to the new version first, watch, then increase.

Plus **feature flags** to turn features on/off without deploying.

---

### 6.3 What is CI/CD?

**Short answer:** An automated pipeline that builds, tests, packages and deploys each service on every code change.

**Explanation:**

Automated pipeline: code push → build → test → package (Docker image) → deploy. Each microservice has its own pipeline (Jenkins, GitHub Actions, GitLab CI, ArgoCD for GitOps).

---

### 6.4 What is observability? The 3 pillars

**Short answer:** Logs say what happened, metrics show numbers over time, and traces follow one request across services.

**Explanation:**

- **Logs:** what happened (detailed events).
- **Metrics:** numbers over time (CPU, latency, error rate) — Prometheus + Grafana.
- **Traces:** the path of one request through many services — Jaeger, Zipkin, **OpenTelemetry** (the standard).

Key trick: a **correlation/trace ID** passed through every call so you can follow one request across all services' logs.

**Interview tip:** Say it like this: "Monitoring tells you something is wrong; observability helps you find why."

---

### 6.5 A request is slow in production. How do you debug it?

**Short answer:** Confirm on the dashboard, find the slow step in a trace, then check that service's logs, resources and recent changes.

**Explanation:**

1. Check the dashboard (latency p95/p99, error rate) to confirm and find when it started.
2. Open a **distributed trace** of a slow request to see which service/span takes the time.
3. Check that service's logs using the trace ID, plus its CPU/memory, DB queries, and downstream calls.
4. Check recent deployments/config changes; roll back if needed.
5. Fix, then add an alert/test so it doesn't repeat.

---

### 6.6 What is a service mesh?

**Short answer:** A layer of sidecar proxies that handles service-to-service security, retries and metrics, so developers don't code it in every service.

**Explanation:**

A layer that handles service-to-service networking (mTLS, retries, traffic splitting, metrics) via sidecar proxies (Envoy) so developers don't code it in every service (newer "ambient" modes do the same job without a sidecar per service). Examples: Istio, Linkerd. Adds complexity — use it only at larger scale.

---

## 7. Likely "scenario" questions

### 7.1 Design the order flow of an e-commerce app.

**Short answer:** An order saga: create the order as pending, reserve stock, charge payment, then confirm; if any step fails, undo the earlier steps.

**Explanation:**

Services: Order, Inventory, Payment, Notification. Order service saves the order as PENDING and publishes `OrderCreated` (via outbox) → Inventory reserves stock → Payment charges (with idempotency key) → on success the order is CONFIRMED and Notification sends email; on failure compensate (release stock, cancel order) — a Saga. Mention: Kafka for events, DB per service, API Gateway + JWT at the front, retries with circuit breaker for the payment gateway, tracing across all.

---

### 7.2 How would you migrate a monolith to microservices?

**Short answer:** Migrate gradually with the Strangler Fig pattern: carve out one well-bounded module at a time behind a gateway while the monolith keeps running.

**Explanation:**

Don't rewrite everything. Use the **Strangler Fig** pattern: put a gateway in front, carve out one low-risk, well-bounded module at a time (e.g., Notifications), route its traffic to the new service, keep the monolith running, repeat. Split the database last and carefully (shared DB first → separate with events/sync).

---

### 7.3 One service is down. How do you make sure the whole system doesn't go down?

**Short answer:** Timeouts + circuit breaker + fallback + bulkhead + async queues for non-critical work + multiple replicas + health checks so Kubernetes restarts it.

---

### 7.4 How do you handle API versioning without breaking clients?

**Short answer:** Keep changes backward-compatible (add fields, don't remove); version in URL (`/v2/orders`) or header when breaking; support old versions for a deprecation period; use contract tests.

---

### 7.5 How do you ensure a message is not processed twice?

**Short answer:** Make consumers idempotent: store processed message IDs (or use a unique constraint) and skip duplicates.

**Explanation:**

Kafka/most brokers give at-least-once delivery, so duplicates are expected.

---

## 8. Words you must be able to explain in one line

| Term | One-liner |
|---|---|
| Stateless service | Keeps no user data in memory between requests, so any copy can serve any request (easy scaling) |
| Horizontal scaling | Add more copies of a service (vs vertical = bigger machine) |
| Sidecar | Helper container running beside your service (e.g., proxy) |
| DLQ (dead-letter queue) | Where messages that keep failing are parked for inspection |
| Eventual consistency | Data syncs up shortly, not instantly |
| Strangler fig | Gradually replace a monolith piece by piece |
| BFF (Backend for Frontend) | A custom backend per client type (mobile/web) |
| Distributed monolith | Microservices that are so tightly coupled they must deploy together — worst of both worlds |
| SLA/SLO/SLI | Promise to customers / internal target / the actual measurement (e.g., 99.9% uptime) |
| Health check | Endpoint (`/health`) that tells Kubernetes whether a service is alive/ready |
| Blue-green / Canary | Safe release strategies (switch all at once / trickle traffic) |
| Contract testing | Verifying that two services agree on their API without running everything together (Pact) |
| API gateway vs load balancer | Load balancer spreads traffic across copies of ONE service; gateway is the front door that routes to MANY services and adds auth/rate limits |
| Cache (Redis) | Keeps frequently read data in fast memory so services don't hit the database every time |
| At-least-once delivery | A message is never lost but may arrive twice, so consumers must be idempotent |

---

## 9. Interview tactics (last-minute)

- **Always give tradeoffs.** "Use X because…, the downside is…, so I'd use Y when…" is what senior interviewers want.
- If you don't know something, say what you do know and how you'd find out: *"I haven't used Kafka in production, but I understand it as a durable event log with consumer groups; I'd choose it for…"*
- Use **one example** (e-commerce order) for every answer; it ties everything together.
- Draw boxes and arrows if there's a whiteboard: Client → Gateway → Services → DB/Queue.
- Ask a **clarifying question** first on design questions ("What scale? Is eventual consistency acceptable?").
- Never say "microservices are always better." Say "it depends on team size and scale."

---

## 10. Tonight's plan (about 2 hours)

1. 20 min: read Section 0 and Part 1 slowly.
2. 30 min: Part 2 and Part 3. Cover the page and say each answer out loud.
3. 30 min: Part 4 (auth flow 4.3 especially) and Part 5.
4. 20 min: Part 6 and Part 7 scenarios. Explain each to a friend or the mirror.
5. 10 min: re-read the 60-second story and the tactics. Sleep well.

*When you have more time, read the [full Microservices guide](./); it goes much deeper.*

---
