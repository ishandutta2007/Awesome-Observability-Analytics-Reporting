# Awesome-Observability-Analytics-Reporting

# Top Observability Analytics & Reporting Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Telemetry Querying, Cross-Signal Correlation & Self-Hosted Analytics Backends*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Analytics & Reporting**. These tools turn raw telemetry—logs, metrics, traces, and events—into answers: what happened, where, why, and how much it cost. The category spans full-stack observability suites (Datadog, Dynatrace, New Relic), log analytics platforms (Splunk, Sumo Logic), and open-source backends that store and query OTLP data without vendor lock-in (SigNoz, Grafana LGTM, Jaeger).

**Examples** include Datadog, New Relic, Dynatrace, Splunk, Grafana Cloud, Honeycomb, Sumo Logic, Looker, Tableau, Power BI, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the backend and dashboard layers**, though the tools solve different problems. **SigNoz** is the most complete open-source OTel-native APM—traces, metrics, logs, and exceptions in a single ClickHouse-backed store with PromQL and SQL querying . **Grafana's LGTM stack** (Tempo/Loki/Mimir) is the open-source standard for teams already on Grafana, but it is three stores and three query languages—cross-signal correlation happens in the dashboard layer, not in one query . **Jaeger** is the CNCF-graduated tracing backend, now built on the OpenTelemetry Collector framework . **OpenObserve** offers the smallest footprint for teams where AGPL fits . The gap versus SaaS is **managed operations and AI-assisted investigation**—Dynatrace Davis AI and Datadog Bits AI improve anomaly detection and root-cause analysis , while open-source backends require you to operate ClickHouse, Cassandra, or object storage yourself .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog](https://www.datadoghq.com/)**  
  **Full-stack observability** with APM, logs, metrics, RUM, and security. **Bits AI** improves anomaly detection and root-cause analysis . **ETR 2026**: ranked as the **most innovative vendor overall**; Net Score 39% . **Strength**: broadest integration catalog and DevSecOps automation . **Best for**: cloud-native engineering teams wanting a single platform across the stack.

- **[Dynatrace](https://www.dynatrace.com/)**  
  **Application performance monitoring** built on end-to-end session views and automated root-cause analysis . **Davis AI** improves anomaly detection and resolution times through ML baseline modeling . **ETR 2026**: Net Score 42% (up 3.5 ppts YoY) . **Best for**: enterprises wanting AI-driven APM with automatic dependency mapping.

- **[New Relic](https://newrelic.com/)**  
  **Usage-based observability** with **Grok** AI-powered assistant—natural language to set up instrumentation, troubleshoot, generate reports, and perform AI-driven root cause analysis . **ETR 2026**: categorized as **Pursuing**—slower growth with less market impact . **Best for**: teams wanting one price for all data with a generous free tier.

- **[Splunk (Cisco)](https://www.splunk.com/)**  
  **Default log aggregator** for infrastructure and security telemetry . **ETR 2026**: combined under Cisco banner; Cisco Net Score up 1.8 ppts YoY . **Strength**: deeply entrenched in enterprise environments; customizable dashboards . **Best for**: organizations needing log management and SIEM with mature ecosystem.

- **[Grafana Cloud](https://grafana.com/)**  
  **Managed LGTM stack**—Grafana, Loki, Tempo, Mimir, Pyroscope. **ETR 2026**: categorized as **Leader** with strong adoption and market share . **Strength**: unrivaled dashboard customization and broad data source support . **Best for**: teams standardized on Prometheus/OpenTelemetry wanting managed Grafana.

- **[Honeycomb](https://www.honeycomb.io/)**  
  **High-cardinality observability** with BubbleUp root-cause analysis and SLOs. **Best for**: teams wanting event-based investigation without per-host licensing.

- **[Sumo Logic](https://www.sumologic.com/)**  
  **Cloud-native SIEM and observability** with Insight Rules Engine (900+ rules), UEBA behavioral models, and ML-driven insights. **Best for**: security operations teams wanting SIEM with built-in threat intelligence.

- **[Looker (Google Cloud)](https://looker.com/)**  
  **BI platform** with LookML semantic modeling—not an observability tool, but included as a reporting/analytics layer that can consume observability data from warehouses.

- **[Tableau](https://www.tableau.com/)**  
  **Visual analytics platform**—not observability-native, but used for reporting on observability data exported to warehouses.

- **[Power BI](https://powerbi.microsoft.com/)**  
  **Microsoft BI platform**—not observability-native, but used for business reporting on telemetry data.

## Open-Source GitHub Projects

- **[SigNoz](https://github.com/SigNoz/signoz)**  
  **OpenTelemetry-native APM** with traces, metrics, logs, and exceptions in **one ClickHouse columnar backend** . **Unified querying**: PromQL and ClickHouse SQL across all signal types . **OTel Collector is the only ingest path**—no proprietary agents . **Pricing**: Cloud Teams from **$49/month minimum plus $0.30/GB** for traces and logs; **BYOC** deployment runs SigNoz Cloud inside your own AWS account . **Self-hosted**: free via Helm or Docker Compose—you operate ClickHouse and the ingestion pipeline . **Best for**: teams wanting a unified OTel-native APM on a single backend—accepting ClickHouse operational ownership or managed cloud pricing.

- **[Grafana (LGTM Stack)](https://github.com/grafana/grafana)**  
  **Open-source visualization layer** (AGPLv3) for metrics, logs, and traces . **Data sources**: 150+ plugins—SQL databases, Loki, Mimir, API, CSV . **Trade-off**: three stores and three query languages (TraceQL, LogQL, PromQL)—cross-signal correlation happens in the dashboard layer, not in one query . **Operational cost**: operating the trio yourself is real platform work . **Best for**: teams already living in Grafana wanting flexible dashboards with full control over data location.

- **[Jaeger](https://github.com/jaegertracing/jaeger)**  
  **CNCF-graduated distributed tracing backend**—v2 rebuilt on the OpenTelemetry Collector framework with native OTLP as the canonical wire format . **Storage**: Cassandra, Elasticsearch, OpenSearch, Badger, or in-memory . **Features**: service dependency graph, trace search by service/operation/tags/duration, trace comparison, remote and adaptive sampling . **Limitation**: **traces only**—logs, cross-signal correlation, LLM-aware views, and cost accounting are assembly required . **Best for**: teams needing a focused, OTel-native tracing backend with zero license cost—accepting Cassandra/Elasticsearch operational ownership .

- **[Grafana Tempo](https://github.com/grafana/tempo)**  
  **Trace backend** storing traces in object storage (S3, GCS, Azure Blob) and querying with **TraceQL** . **Metrics-generator** produces span metrics and service graphs . **Limitation**: **no UI of its own**—Grafana is required; usually one part of an LGTM assembly . **Best for**: teams already on Grafana wanting object-storage trace retention with a query language.

- **[OpenObserve](https://github.com/openobserve/openobserve)**  
  **Single-binary observability platform** (AGPL-3.0) for logs, metrics, traces, and RUM—**Parquet columnar storage** with claimed **up to 140× lower storage cost than ELK**. **Best for**: teams wanting the smallest footprint for observability storage—if AGPL licensing fits .

### Additional Strong Open-Source Options

- **Apache Superset** — Open-source BI platform (Apache-2.0) with no-code chart building, SQL editor, lightweight semantic layer, caching, and role permissions . **Best for**: data teams wanting highly customizable dashboards on warehouse data—not observability-native.
- **Metabase** — Open-source BI tool (AGPL) with visual query builder, SQL editor, drill-downs, models/metrics, subscriptions, and alerts . **Best for**: business users wanting fast self-service dashboards—not deep infrastructure monitoring .
- **Prometheus** — CNCF-graduated metrics collection and alerting; pairs with Grafana for dashboards. **ETR 2026**: Net Score 45%—highest spending momentum alongside Google Cloud Observability .

**Frameworks for building custom systems**: For a **unified OTel-native APM on a single backend**, **SigNoz** provides traces, metrics, logs, and exceptions in one ClickHouse store with PromQL and SQL querying . For a **modular open-source stack with flexible dashboards**, **Grafana** with Prometheus/Mimir, Loki, and Tempo lets you assemble what you need—accepting three stores and three query languages . For **traces alone at zero license cost**, **Jaeger** provides CNCF-graduated tracing with native OTLP and pluggable storage . For **business-facing KPI dashboards**, **Metabase** or **Superset** cover the BI use case . **No open-source project matches Dynatrace Davis AI's automated root-cause analysis** or **Datadog Bits AI's anomaly detection**—those are commercial AI capabilities .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Observability analytics vs. BI reporting are distinct**: Datadog, Dynatrace, New Relic, Splunk, Honeycomb, and Sumo Logic are **observability platforms**—they store and query telemetry with APM, log analytics, and AI-assisted investigation . Looker, Tableau, and Power BI are **BI platforms**—they report on data in warehouses, not live telemetry . SigNoz, Grafana LGTM, and Jaeger are **open-source observability backends** . Metabase and Superset are **open-source BI tools** . These solve different problems and are often combined.
- **Open-source backends require operational ownership**: SigNoz requires you to operate ClickHouse and the ingestion pipeline . Jaeger requires Cassandra or Elasticsearch at production trace volume . Grafana's LGTM stack is three stores and three query languages—correlating across signals happens in the dashboard layer . "Free" software still incurs infrastructure and operator time.
- **Cross-signal querying varies significantly**: SigNoz exposes one queryable surface across traces, metrics, logs, and exceptions . Grafana's LGTM stack runs a separate store and query language per signal—cross-signal correlation is a tab-switching exercise unless wired in the dashboard layer . Jaeger is traces-only .
- **ETR 2026 momentum data is survey-based**: Net Scores reflect positive spending plans minus negative spending plans from 301 IT decision makers . Dynatrace (42%), Datadog (39%), Google Cloud Observability (46%), and Prometheus (45%) show the highest spending momentum . Open-source and freemium tools face skepticism at enterprise scale—panelists cite integration issues and operational complexity .

---

**Made for platform engineers, SREs, and observability architects evaluating analytics and reporting infrastructure.**  
Let's make observability analytics choices more open, signal-aware, and honestly scoped.
