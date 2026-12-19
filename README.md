![Awesome Observability Analytics & Reporting Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flatssquare&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔭 Awesome-Observability-Analytics-Reporting

## 🚀 Top Observability Analytics & Reporting Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Telemetry Querying, Cross-Signal Correlation & Self-Hosted Analytics Backends*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Analytics & Reporting**. These tools turn raw telemetry—logs, metrics, traces, and events—into answers: what happened, where, why, and how much it cost. The category spans full-stack observability suites (Datadog, Dynatrace, New Relic), log analytics platforms (Splunk, Sumo Logic), and open-source backends that store and query OTLP data without vendor lock-in (SigNoz, Grafana LGTM, Jaeger).

**Examples** include Datadog, New Relic, Dynatrace, Splunk, Grafana Cloud, Honeycomb, Sumo Logic, Looker, Tableau, Power BI, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the backend and dashboard layers**, though the tools solve different problems. **SigNoz** is the most complete open-source OTel-native APM—traces, metrics, logs, and exceptions in a single ClickHouse-backed store with PromQL and SQL querying. **Grafana's LGTM stack** (Tempo/Loki/Mimir) is the open-source standard for teams already on Grafana, but it is three stores and three query languages—cross-signal correlation happens in the dashboard layer, not in one query. **Jaeger** is the CNCF-graduated tracing backend, now built on the OpenTelemetry Collector framework. **OpenObserve** offers the smallest footprint for teams where AGPL fits. The gap versus SaaS is **managed operations and AI-assisted investigation**—Dynatrace Davis AI and Datadog Bits AI improve anomaly detection and root-cause analysis, while open-source backends require you to operate ClickHouse, Cassandra, or object storage yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global observability software market is valued at roughly **$3.35B–$4.75B** in 2026 for core observability (and **$11.7B–$12.1B+** including broader APM and infrastructure monitoring), growing at ~15% CAGR. The market is **concentrated at the top** among enterprise platform leaders (Datadog, Dynatrace, Splunk, New Relic), while remaining **moderately fragmented across the broader ecosystem** due to tool sprawl, OpenTelemetry standardization, and a growing long tail of open-source and specialized point solutions.

## ☁️ SaaS/Hosted Platforms

| Platform | Category / Focus | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Power BI](https://powerbi.microsoft.com/)** | Microsoft BI and business telemetry reporting platform | **~$245B+** (Microsoft Corp. annual revenue) | Pro from **$14/user/month**; Premium Per User (PPU) **$24/user/month** (annual) | Free forever (Desktop & personal `My workspace`): **1 GB** model limit, **8** refreshes/day, **no cloud sharing** without Pro/PPU |
| **[Looker (Google Cloud)](https://looker.com/)** | Enterprise BI platform with LookML semantic modeling | **~$40B+** (Google Cloud annual run-rate; acquired for $2.6B) | Standard Edition from **~$5,000/month** (includes 10 Standard + 2 Developer users); extra Viewers **~$30/user/mo** | **90-day** trial/evaluation period via Google Cloud / partner setup (no permanent free tier; Looker Studio is separate) |
| **[Tableau](https://www.tableau.com/)** | Visual analytics and BI reporting platform | **~$34B+** (Salesforce annual revenue; acquired for $15.7B) | Standard from **$15/user/month** (Viewer), **$42/user/month** (Explorer), **$75/user/month** (Creator), billed annually | **14-day** free trial of Tableau Cloud & Desktop (Creator tier); Tableau Public is free forever (public workbooks only) |
| **[Datadog](https://www.datadoghq.com/)** | Full-stack observability (APM, logs, metrics, RUM, security) with Bits AI | **~$4.28B** TTM revenue (~$40B–$45B market cap) | Infrastructure Pro from **$15/host/month** (annual); APM from **$31/host/month**; Logs **$0.10/GB** ingested + **$1.70/M** events indexed | Free forever: up to **5 hosts**, **1-day** metric retention (no APM/Logs). **14-day** full-platform free trial |
| **[Splunk (Cisco)](https://www.splunk.com/)** | Enterprise log management, SIEM, and observability | **~$4.0B+** annual software run-rate (acquired by Cisco for $28B) | Custom quote; entry-level Splunk Cloud deployments typically start around **$1,800+/year** | **14–15 day** free trial up to **5 GB/day** ingest (no permanent free tier) |
| **[Dynatrace](https://www.dynatrace.com/)** | Enterprise APM with Davis AI and automatic dependency mapping | **~$2.18B** TTM revenue (~$13B–$15B market cap) | Full-Stack from **$0.01/memory-GiB-hour** (~$58/mo for 8 GiB); Infrastructure **$0.04/hour**; Logs **$0.20/GiB** ingest | **15-day** free trial (no permanent free tier) |
| **[New Relic](https://newrelic.com/)** | Unified telemetry platform with Grok AI assistant | **~$750M–$900M** est. revenue (acquired for $6.5B) | **$0.40/GB** beyond free tier (Original Data); **$0.60/GB** (Data Plus) | Free forever: **100 GB/month** data ingest, **1** full platform user, unlimited basic users |
| **[Sumo Logic](https://www.sumologic.com/)** | Cloud-native SIEM and log/observability analytics | **~$300M** est. revenue (acquired for $1.7B) | Credit-based; Essentials credits list from **~$0.15/credit** (or Cloud Flex ~$2.05–$3.14/TB scanned) | Free account: **~20 daily credits**, **7-day** retention, **3** users. **30-day** evaluation trial (~1 GB/day) |
| **[Grafana Cloud](https://grafana.com/)** | Managed LGTM stack (Grafana, Loki, Tempo, Mimir, Pyroscope) | **~$200M–$300M+** est. ARR (~$3B–$4B valuation) | Pro from **$19/month** base + **$6.50/1K** active metric series, **$0.40/GB** logs/traces | Free forever: **10K** active metric series, **50 GB** logs, **50 GB** traces, **14-day** retention, **3** users |
| **[Honeycomb](https://www.honeycomb.io/)** | High-cardinality observability with BubbleUp RCA and SLOs | **~$100M+** est. valuation (Private VC-backed) | Pro from **$150/month** (includes **50M** events/month and **250M** metric data points) | Free forever: **20M** events/month, **100M** metric data points/month, **2** triggers |

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub Stars_Count, descending)*

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  **Open-source BI & data exploration platform** (Apache-2.0) with no-code chart building, SQL IDE, lightweight semantic layer, caching, and role-based permissions. **Best for**: data teams wanting highly customizable dashboards on warehouse data—not observability-native.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  **CNCF-graduated metrics collection & alerting system** with a dimensional time-series data model and PromQL. Pairs with Grafana for dashboards. **ETR 2026**: Net Score 45%—highest spending momentum alongside Google Cloud Observability.

- **[Grafana (LGTM Stack)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  **Open-source visualization layer** (AGPLv3) for metrics, logs, and traces. **Data sources**: 150+ plugins—SQL databases, Loki, Mimir, API, CSV. **Trade-off**: three stores and three query languages (TraceQL, LogQL, PromQL)—cross-signal correlation happens in the dashboard layer, not in one query. **Best for**: teams already living in Grafana wanting flexible dashboards with full control over data location.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  **High-performance columnar OLAP database** widely used as the storage and query engine behind modern observability backends (including SigNoz and custom log/trace pipelines). **Best for**: teams building high-volume, real-time telemetry analytics with SQL.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  **Open-source BI tool** (AGPL) with visual query builder, SQL editor, drill-downs, models/metrics, subscriptions, and alerts. **Best for**: business users wanting fast self-service dashboards—not deep infrastructure monitoring.

- **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  **CNCF-graduated distributed tracing backend**—v2 rebuilt on the OpenTelemetry Collector framework with native OTLP as the canonical wire format. **Storage**: Cassandra, Elasticsearch, OpenSearch, Badger, or in-memory. **Limitation**: **traces only**. **Best for**: teams needing a focused, OTel-native tracing backend with zero license cost.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  **Single-binary observability platform** (AGPL-3.0) for logs, metrics, traces, and RUM—**Parquet columnar storage** with claimed **up to 140× lower storage cost than ELK**. **Best for**: teams wanting the smallest footprint for observability storage—if AGPL licensing fits.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  **OpenTelemetry-native APM** with traces, metrics, logs, and exceptions in **one ClickHouse columnar backend**. **Unified querying**: PromQL and ClickHouse SQL across all signal types. **OTel Collector is the only ingest path**—no proprietary agents. **Self-hosted**: free via Helm or Docker Compose. **Best for**: teams wanting a unified OTel-native APM on a single backend.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  **Fast, cost-effective time-series database & monitoring solution** compatible with Prometheus/PromQL and MetricsQL. **Best for**: high-cardinality metrics at scale with lower RAM/disk footprint than standard Prometheus.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  **Distributed search & analytics engine** (Apache-2.0) forked from Elasticsearch, commonly paired with OpenSearch Dashboards for log analytics, SIEM, and trace analytics. **Best for**: teams wanting an Apache-2.0 ELK alternative.

- **[Grafana Tempo](https://github.com/grafana/tempo)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers)  
  **Trace backend** storing traces in object storage (S3, GCS, Azure Blob) and querying with **TraceQL**. **Metrics-generator** produces span metrics and service graphs. **Limitation**: **no UI of its own**—Grafana is required. **Best for**: teams already on Grafana wanting object-storage trace retention.

---

**Frameworks for building custom systems**: For a **unified OTel-native APM on a single backend**, **SigNoz** provides traces, metrics, logs, and exceptions in one ClickHouse store with PromQL and SQL querying. For a **modular open-source stack with flexible dashboards**, **Grafana** with Prometheus/Mimir, Loki, and Tempo lets you assemble what you need—accepting three stores and three query languages. For **traces alone at zero license cost**, **Jaeger** provides CNCF-graduated tracing with native OTLP and pluggable storage. For **business-facing KPI dashboards**, **Metabase** or **Superset** cover the BI use case. **No open-source project matches Dynatrace Davis AI's automated root-cause analysis** or **Datadog Bits AI's anomaly detection**—those are commercial AI capabilities.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Observability-Analytics-Reporting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Observability-Analytics-Reporting&type=date&legend=top-left)

## 💖 Support

Thank you for visiting and using **Awesome-Observability-Analytics-Reporting**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing updates
- 📢 **Sharing** it with your engineering & SRE peers
- ☕ **Buying a coffee** / sponsoring via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Observability analytics vs. BI reporting are distinct**: Datadog, Dynatrace, New Relic, Splunk, Honeycomb, and Sumo Logic are **observability platforms**—they store and query telemetry with APM, log analytics, and AI-assisted investigation. Looker, Tableau, and Power BI are **BI platforms**—they report on data in warehouses, not live telemetry. SigNoz, Grafana LGTM, and Jaeger are **open-source observability backends**. Metabase and Superset are **open-source BI tools**. These solve different problems and are often combined.
- **Open-source backends require operational ownership**: SigNoz requires you to operate ClickHouse and the ingestion pipeline. Jaeger requires Cassandra or Elasticsearch at production trace volume. Grafana's LGTM stack is three stores and three query languages—correlating across signals happens in the dashboard layer. "Free" software still incurs infrastructure and operator time.
- **Cross-signal querying varies significantly**: SigNoz exposes one queryable surface across traces, metrics, logs, and exceptions. Grafana's LGTM stack runs a separate store and query language per signal—cross-signal correlation is a tab-switching exercise unless wired in the dashboard layer. Jaeger is traces-only.
- **ETR 2026 momentum data is survey-based**: Net Scores reflect positive spending plans minus negative spending plans from 301 IT decision makers. Dynatrace (42%), Datadog (39%), Google Cloud Observability (46%), and Prometheus (45%) show the highest spending momentum. Open-source and freemium tools face skepticism at enterprise scale—panelists cite integration issues and operational complexity.

---

**Made for platform engineers, SREs, and observability architects evaluating analytics and reporting infrastructure.**  
Let's make observability analytics choices more open, signal-aware, and honestly scoped.
