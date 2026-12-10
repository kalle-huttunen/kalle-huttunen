# Kalle Huttunen

Independent IT architect in Kuopio, Finland. I take on the hardest IT problems from scratch, often ones several people have already called impossible, and build the missing pieces until the whole thing works.

I came up through helpdesk, service desk, systems administration and projects before moving into architecture. Most of what I build rests on the same basics: identity and access management, the data lifecycle, integrations, security and controlled rollouts.

[kmhit.fi](https://kmhit.fi) · kalle.huttunen@kmhit.fi · [LinkedIn](https://linkedin.com/in/kalle-huttunen)

## Projects

### [EuroID](https://github.com/kalle-huttunen/EuroID-public)

Identity governance and administration (IGA) platform. HR data becomes one golden record per person, a policy engine decides who gets which access, and Temporal workflows provision it to Entra ID, Active Directory, Okta, SCIM, ServiceNow, GitHub and others. Reconciliation finds manual changes made in the target systems. A proof of concept, not a deployed product.

NestJS · Temporal · MongoDB · React · TypeScript

<a href="https://github.com/kalle-huttunen/EuroID-public"><img src="images/euroid-dashboard.png" alt="EuroID dashboard: identities, open drifts, access reviews and connector health" width="720"></a>

### [Logistics Management](https://github.com/kalle-huttunen/logistics-management)

Logistics management web application for a Finnish transport operator. Covers customer order placement, dispatch and fleet calendar scheduling, mobile driver load and work-time logging, and Fennoa invoicing integration, backed by PostgreSQL Row-Level Security, TOTP MFA, and server-side Deno Edge Functions. Reference snapshot, not deployed.

React · TypeScript · Tailwind CSS · Supabase PostgreSQL · Deno

<a href="https://github.com/kalle-huttunen/logistics-management"><img src="images/logistics-paneeli.png" alt="Logistics Management dispatch kanban board with route line and KPI filters" width="720"></a>

### [Hobby Events](https://github.com/kalle-huttunen/hobby-events-public)

Multi-country hobby event aggregation pipeline across 1,340+ YAML-configured sources. Routes API and iCal feeds to deterministic parsers and HTML pages through a cost-tiered extraction cascade (JSON-LD, CSS templates, pattern auto-detection, and Claude Haiku fallback), followed by country-aware normalization, geocoding, deduplication, and PostGIS storage.

Python · Playwright · Claude Haiku · PostgreSQL · PostGIS

<a href="https://github.com/kalle-huttunen/hobby-events-public"><img src="images/hobby-events-pipeline.svg" alt="Hobby Events extraction and normalization pipeline" width="720"></a>

### [Trading Tool](https://github.com/kalle-huttunen/trading-tool-public)

Systematic trading platform for US equities and ETFs via Alpaca. Strategies emit pure Signal intent objects so backtests and broker execution share one order-sizing and risk pipeline, gated by an evidence-based paper-to-live promotion workflow, shadow paper-twin drift monitoring, per-ticker news quarantines, and multi-layer kill switches. Reference snapshot, not deployed.

Python · FastAPI · PostgreSQL · React · TypeScript

<a href="https://github.com/kalle-huttunen/trading-tool-public"><img src="images/trading-tool-dashboard.png" alt="Trading Tool portfolio dashboard with equity curve and four ETF strategy cards" width="720"></a>

### [DepotGrid](https://github.com/kalle-huttunen/depotgrid-public)

Cloud-native digital game storefront, content-addressed binary distribution depot (`depotctl`), double-entry commerce ledger, and progressive Kubernetes delivery platform. Pull-based Flux GitOps reconciles Cosign-signed distroless digests enforced by Kyverno, FastCDC delta chunks stream directly against object storage outside the cluster ingress, double-entry PostgreSQL ledgers pair with transactional NATS JetStream outboxes, and OpenTelemetry burn-rate SLO gates drive automatic Argo Rollouts and Envoy Gateway rollbacks. Reference architecture, runnable locally on `k3d` Kubernetes and Docker Compose.

Go · Connect-RPC · PostgreSQL · NATS JetStream · React · Kubernetes · Flux · OpenTelemetry

<a href="https://github.com/kalle-huttunen/depotgrid-public"><img src="images/depotgrid-architecture.svg" alt="DepotGrid five-pillar runtime architecture and closed-loop GitOps and SLO delivery workflow" width="720"></a>

### [chatbot-widget](https://github.com/kalle-huttunen/chatbot-widget)

Dependency-free chat widget for a website. Plain JavaScript and CSS in the browser, one PHP file that talks to the OpenAI API so the key stays on the server, and optional HubSpot lead capture. English and Finnish. MIT licensed.

JavaScript · CSS · PHP
