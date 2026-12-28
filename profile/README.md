# Sentin8 - The Enterprise Platform

**Autonomous, Quantum-Safe, Ultra-Low-Latency Enterprise Core.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/Sentin8/sentin8/blob/main/LICENSE)
[![Website](https://img.shields.io/badge/website-sentin8.dev-1a73e8.svg)](https://sentin8.dev)

**Sentin8 is [OpenID Certified](https://sentin8.dev/certification)** - certified by the OpenID Foundation.

Sentin8 is the shared infrastructure platform beneath all verticals - identity (Auth/Proxy), event transport (Bus), data storage, scheduling, workflow orchestration, admin UI rendering, telemetry, and the AI plane (capabilities plus the in-fleet model runtime). Every vertical is composed entirely on these platform services; no vertical implements its own identity, events, or infrastructure.

## Infrastructure independence

**Sentin8** and its verticals redefine infrastructure independence by
delivering massive scale directly onto bare-metal, private cloud, and all
major public cloud environments - including **AWS, GCP, and Azure**.
Engineered to bypass the complexity and overhead of Kubernetes or heavy
service meshes, Sentin8 features native auto-scaling and self-healing
capabilities built directly into its core with **minimal to no external
dependencies**. It is purpose-built for ultra-low latency and maximum
efficiency, proven in testing to power real-time services with a blistering
throughput of 5,000,000 transactions per second (TPS). With Sentin8, you
get cloud-native resilience and elite performance, stripped of the
operational tax.

Architected for ultimate versatility, Sentin8 is being designed and tested
to power infrastructure across the entire business spectrum, from
**Tier 1 global enterprises to fast-growing startups**. Whether you are
managing massive legacy workloads at the highest enterprise scale or
launching a lean, high-velocity application from a garage, Sentin8
provides the exact same battle-tested reliability and performance to
match your operational needs.

> **A note on our history.** If you found your way here looking for
> **PRIME** - `authPrime`, `exchangePRIME`, and family - you're in the
> right place. Those projects are this one: our open-source
> work is now rebranded to **Sentin8** (this platform is **Sentin8**) to
> avoid confusion with other brand names and products. At the same
> time we left our self-hosted **Apache SVN** behind and moved
> everything to GitHub. The lineage goes back further than you might
> expect - here's a fun LinkedIn read from 2017, when the platform was
> still called PRIME and still lived on SVN:
> [Advanced Hybrid Securities Exchange](https://www.linkedin.com/pulse/advanced-hybrid-securities-exchange-hamid-jahanzad/).

## Platform Services

Sentin8 ships as a set of independent services organized in a boot-tier DAG:

### Tier 0 - Supervision

| Service | Domain | What it does |
|---|---|---|
| **[Sentin8:Captain](https://github.com/Sentin8/sentin8-captain)** | Process Supervisor | Health-gated tier spawning, rolling zero-downtime upgrades, the Valkey service registry that every other service resolves through |

### Tier 1 - Certificate Authority

| Service | Domain | What it does |
|---|---|---|
| **[Sentin8:Acme](https://github.com/Sentin8/sentin8-acme)** | PKI / Certificate Authority | Root CA, workload certificate issuance, TLS cert lifecycle for all platform and vertical services |

### Tier 2 - Identity & Domain Truth

| Service | Domain | What it does |
|---|---|---|
| **[Sentin8:Auth](https://github.com/Sentin8/sentin8-auth)** | Identity Provider | JWT/M2M/ID/refresh/OIDC token issuance, JWKS authority, certificate-bound M2M, OAuth scopes, RBAC authorization (Shield engine), OIDC FAPI/SAAI suites |
| **[Sentin8:Sys](https://github.com/Sentin8/sentin8-sys)** | Org/Env Lifecycle | Organization and environment creation/deletion, platform policy templates, branding, the hostname resolver every service's embedded TLS layer calls, service enablement events (`sentin8:sys:service:updated`), audit ingest (`POST /v1/audit`) |

### Tier 3 - Ingress, Events & Middleware

| Service | Domain | What it does |
|---|---|---|
| **[Sentin8:Proxy](https://github.com/Sentin8/sentin8-proxy)** | TLS Ingress Router | L4 SNI routing → L7 TLS termination, hostname→instance resolution, per-request context injection (`X-Sentin8-*` headers) |
| **[Sentin8:Bus](https://github.com/Sentin8/sentin8-bus)** | Event Transport | Durable Valkey Streams transport, local outbox relay, producer path (outbox → `POST /v1/produce`), consumer groups, SSE push, DLQ management |
| **[Sentin8:DB](https://github.com/Sentin8/sentin8-db)** | Persistence Gateway | Structured-persistence gateway: parameterized statement execution, schema and table introspection, posture checks, RLS tenant context set from the caller's token |
| **[Sentin8:Storage](https://github.com/Sentin8/sentin8-storage)** | Object Storage | Per-environment buckets with env-scoped RLS, M2M-authenticated object API, time-boxed signed URLs so untrusted clients never hold platform credentials |
| **[Sentin8:Post](https://github.com/Sentin8/sentin8-post)** | Message Delivery | Durable notification inbox written in the same transaction as the domain change, hybrid LISTEN/NOTIFY + safety-poll relay, in-app channel plus Bus `notification.received` events and external gateways (email/push/SMS) |
| **[Sentin8:SMS](https://github.com/Sentin8/sentin8-sms)** | Self-Hosted SMS | SMS delivery over GSM modems the operator owns - per-environment modem registry, durable outbound queue with retries and status-report correlation, multipart inbound reassembly, and a complete event stream |
| **Sentin8:Push** | Push Delivery | Device registry, live SSE delivery, APNs/FCM provider dispatch for suspended apps, retained backlog replay - the transport is chosen per device |
| **[Sentin8:Cron](https://github.com/Sentin8/sentin8-cron)** | Scheduler | Recurring job scheduling - invoice runs, statement generation, session timing, EOD processing |
| **[Sentin8:Stat](https://github.com/Sentin8/sentin8-stat)** | Telemetry | Business metrics aggregation, event ingestion, observability data for dashboards and KPIs |
| **[Sentin8:Secrets](https://github.com/Sentin8/sentin8-secrets)** | Secret Management | Secure credential storage, secret references - never plaintext in application tables |
| **[Sentin8:Keys](https://github.com/Sentin8/sentin8-keys)** | Signing Keys | Protocol signing-key boundary - per-tenant keys registered by role and label, ML-DSA-65 signatures over caller-supplied canonical bytes, sealed key custody, immediate revocation |
| **[Sentin8:Sign](https://github.com/Sentin8/sentin8-sign)** | Electronic Signatures | AdES/QES signature ceremonies - session-bound signer approval, provider gateway, append-only evidence |
| **[Sentin8:AI](https://github.com/Sentin8/sentin8-ai)** | AI Capabilities | Embeddings, chat, completions and document ingestion behind the same authorization pipeline as every other service |
| **[Sentin8:Infer](https://github.com/Sentin8/sentin8-infer)** | Model Runtime | The platform's own model runtime: AI inference - text generation and embeddings - served in-process from operator-enrolled weights over the OpenAI-compatible wire, so an AI feature can be answered inside the deployment. No outside provider, no prompt leaving the fleet, exact token accounting, accelerator when present, CPU otherwise |
| **[Sentin8:Func](https://github.com/Sentin8/sentin8-func)** | WASM Functions | Tenant-authored executable hooks via WASM module execution - custom logic triggered by events or schedules |
| **[Sentin8:Flow](https://github.com/Sentin8/sentin8-flow)** | Workflow Engine | Multi-step workflow orchestration with retries, wait states, idempotency keys - payment flows, provisioning, subscription lifecycle |

### Tier 4 - Platform Business Services

| Service | Domain | What it does |
|---|---|---|
| **[Sentin8:App](https://github.com/Sentin8/sentin8-app)** | App Store | Application registry and app-instance lifecycle - listings with declared security roles and visibility tiers, installs into environments, DCR client provisioning, domain and role wiring, per-request runtime context |
| **[Sentin8:Command](https://github.com/Sentin8/sentin8-command)** | Tenant Environment Command Center | Operators build, review, and change tenant environments through one client-independent chat, plan, approval, and recovery state across the enrolled owner services |

### Tier 5 - Client Infrastructure

| Service | Domain | What it does |
|---|---|---|
| **[Sentin8:BFF](https://github.com/Sentin8/sentin8-bff)** | Proxy & Delegation Gateway | OAuth token custody server-side, proxy to downstream services (`/proxy/*`), three transport tiers (HTTP queries, SSE `/subscribe`, chat WebSocket `/ws`), delegation gateway for CIBA/M2M, tenant resolution, scope downscoping |
| **[Sentin8:Web](https://github.com/Sentin8/sentin8-web)** | App Host | Single-instance static host for every Flutter web app - app directories discovered at request time from `captain:app_dir:{slug}`, SPA fallback and asset streaming, bootstrap patching for in-app webviews, COOP/COEP headers for multi-threaded WASM |

## Flutter Apps & SDKs

| Repository | Description |
|---|---|
| [`sentin8-flutter`](https://github.com/Sentin8/sentin8-flutter) | Shared Flutter package (native + web infrastructure for all apps) |
| [`sentin8-auth-ui`](https://github.com/Sentin8/sentin8-auth-ui) | Auth platform Flutter app (sign-in/consent UI) |
| [`sentin8-dash`](https://github.com/Sentin8/sentin8-dash) | Admin UI rendering engine - renders vertical SDUI admin pages at runtime without compile-time knowledge |
| [`sentin8-site-engine`](https://github.com/Sentin8/sentin8-site-engine) | `@sentin8/site-engine` - shared Docusaurus engine (theme, components, harvester) behind sentin8.dev and every `{vertical}.dev` |
| [`sentin8-site`](https://github.com/Sentin8/sentin8-site) | Public platform website at [sentin8.dev](https://sentin8.dev/) (harvests docs from all unit repos) |
| [`sentin8-sdk`](https://github.com/Sentin8/sentin8-sdk) | Shared workspace: core crates, identity, TLS, Bus, the Shield policy engine, shell utilities, and the facade crate (`sentin8`) - all verticals consume exclusively through this git pin |
| [`sentin8-cli`](https://github.com/Sentin8/sentin8-cli) | Bootstrap CLI - database creation, vertical init, service enrollment, captain control |
| [`sentin8-captain`](https://github.com/Sentin8/sentin8-captain) | Process supervisor - health-gated tier spawning, rolling upgrades, fleet management |
| [`sentin8-packaging`](https://github.com/Sentin8/sentin8-packaging) | Debian package split + vendored registry distribution |
| [`sentin8-e2e`](https://github.com/Sentin8/sentin8-e2e) | Playwright cross-service end-to-end suites for the platform |
| [`sentin8-e2e-engine`](https://github.com/Sentin8/sentin8-e2e-engine) | Shared end-to-end test engine behind `sentin8-e2e` and every vertical's suite |
| [`sentin8-auth-oidf`](https://github.com/Sentin8/sentin8-auth-oidf) | Automation for the OpenID Foundation conformance suite against Sentin8:Auth |
| [`sentin8-console-auth`](https://github.com/Sentin8/sentin8-console-auth) | Forward-auth front for the dev pgAdmin console - a full OIDC round trip against Sentin8:Auth, identity handed over by header |
| [`sentin8-ci`](https://github.com/Sentin8/sentin8-ci) | Org-wide CI: the reusable workflow library every repo calls, plus the sync tooling that keeps them aligned |

## Vertical Dependencies

All verticals depend on these platform services:

| Platform Service | What the vertical gets | Direction |
|---|---|---|
| **[Sentin8:Acme](https://github.com/Sentin8/sentin8-acme)** | Root CA + workload certificates for every service identity | vertical → acme (cert issuance) |
| **[Sentin8:Auth](https://github.com/Sentin8/sentin8-auth)** | Identity, sign-in, JWT/M2M/refresh/OIDC tokens, JWKS, RBAC, Shield authorization | vertical → Auth (verification + M2M identity) |
| **[Sentin8:Proxy](https://github.com/Sentin8/sentin8-proxy)** | TLS termination, hostname→instance resolution, request context injection | vertical ← Proxy (single ingress) |
| **[Sentin8:BFF](https://github.com/Sentin8/sentin8-bff)** | Client token custody, proxy, delegation gateway, tenant resolution | vertical ← BFF (user tokens proxied to services) |
| **[Sentin8:Bus](https://github.com/Sentin8/sentin8-bus)** | Durable event transport, outbox relay, consumer groups, SSE push, DLQ | vertical → Bus (produce + consume events) |
| **[Sentin8:DB](https://github.com/Sentin8/sentin8-db)** | Persistence gateway - parameterized SQL, introspection, RLS context from the caller's token | vertical → DB (schema-per-service) |
| **[Sentin8:Flow](https://github.com/Sentin8/sentin8-flow)** | Multi-step workflow orchestration (retries, wait states, idempotency) | vertical → Flow (workflow execution) |
| **[Sentin8:Cron](https://github.com/Sentin8/sentin8-cron)** | Recurring job scheduling (EOD, statements, invoice runs) | vertical → Cron (schedule registration) |
| **[Sentin8:Func](https://github.com/Sentin8/sentin8-func)** | Tenant-authored WASM hook execution | vertical ← Func (proxy-back handlers) |
| **[Sentin8:Storage](https://github.com/Sentin8/sentin8-storage)** | Object/file storage for documents, attachments, statements | vertical → Storage (document PUT/GET) |
| **[Sentin8:Stat](https://github.com/Sentin8/sentin8-stat)** | Business metrics aggregation and telemetry | vertical → Stat (event ingestion) |
| **[Sentin8:Sys](https://github.com/Sentin8/sentin8-sys)** | Organization/environment lifecycle, hostname resolver, audit ingest, service enablement events | vertical ← Sys (env-init triggers, audit API) |
| **[Sentin8:App](https://github.com/Sentin8/sentin8-app)** | App store management and listing administration | vertical → App (store listings) |
| **[Sentin8:Secrets](https://github.com/Sentin8/sentin8-secrets)** | Secure credential/secret storage (reference-only) | vertical → Secrets (credential refs) |
| **[Sentin8:Keys](https://github.com/Sentin8/sentin8-keys)** | Protocol signing keys - ML-DSA-65 signatures over exact canonical bytes, sealed custody, immediate revocation | vertical → Keys (protocol signing) |
| **[Sentin8:AI](https://github.com/Sentin8/sentin8-ai)** | The AI plane: prompts, inference, retrieval, agents, budgets, moderation, and traces | vertical → AI (AI features behind one governed surface) |
| **[Sentin8:Infer](https://github.com/Sentin8/sentin8-infer)** | The platform's own model runtime - AI inference for text generation and embeddings that stays inside the deployment | vertical → AI → Infer (AI plane policy, runtime execution) |
| **Sentin8:Push** | Device reachability for notifications - live stream, APNs/FCM background delivery, retained backlog replay | vertical → Push (via Post's push channel) |
| **[Sentin8:Sign](https://github.com/Sentin8/sentin8-sign)** | Digital signature infrastructure | vertical → Sign (document/signing) |
| **[Sentin8:SMS](https://github.com/Sentin8/sentin8-sms)** | Self-hosted SMS delivery over the operator's own GSM modems | vertical → SMS (via Post's SMS channel) |
| **[Sentin8:Command](https://github.com/Sentin8/sentin8-command)** | Operator discovery, planning, approval and verification of tenant environment changes | vertical → Command (enrolled owner operations; Command calls the owner API back) |
| **[Sentin8:Web](https://github.com/Sentin8/sentin8-web)** | Static host for every Flutter web app (app shell, assets, COOP/COEP) | vertical ← Web (app hosting) |

## Platform Invariants

- **Single identity plane** - Sentin8:Auth is the *only* issuer, JWKS authority, and authentication authority. No service mints its own sessions, API keys, or credentials
- **Zero compile-time vertical knowledge** - sentin8 never depends on a vertical; verticals depend on sentin8 exclusively through the SDK git pin
- **Certificate identity everywhere** - PostgreSQL 18 + Valkey both run on TLS-only certificate identity; no data-plane passwords anywhere in the stack
- **Event-driven env-init** - platform emits `sentin8:sys:service:updated` events; verticals self-initialize their tenants idempotently
- **Shield is the only name** - the declarative-policy engine (`sentin8-policy`) is branded Shield; never referenced by its vendor name

---

**Architecture & Design:** sentin8 and its underlying concepts were designed by [Hamid Jahanzad](https://www.linkedin.com/in/hamidjahanzad/).
