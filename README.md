# Awesome-Remote-Agent-Configuration

## Top Remote Agent Configuration Ecosystem

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Remote Agent Configuration Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Remote-Agent-Configuration?style=flat-square&logo=github&color=gold" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Remote-Agent-Configuration?style=flat-square&logo=github&color=blue" alt="Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Remote-Agent-Configuration?style=flat-square&logo=github&color=green" alt="Issues" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Remote-Agent-Configuration?style=flat-square&logo=github&color=orange" alt="Last Commit" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Remote-Agent-Configuration?style=flat-square&logo=github&color=red" alt="License" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Remote Agent Configuration** market spans **Feature Management** (~$4.2B, growing at 20% CAGR), **Observability Agent Config** (~$3.8B), and **Device Fleet Management** (~$2.1B). The sector is **moderately concentrated** at the enterprise tier (Dynatrace, Datadog, LaunchDarkly dominate) but **highly fragmented** in the mid-market/SMB segment with 15+ viable open-source and SaaS alternatives. No single vendor achieves "winner-take-all" dynamics due to distinct layer requirements (feature flags ≠ observability agents ≠ device management).

---

## 🏢 SaaS/Hosted Platforms

Sorted by **Company Valuation/Revenue (Descending)** — reflecting market leadership and enterprise adoption.

| Product | Category | Starting Price (USD) | Free Tier Limits | Company Size (Valuation/Revenue) | Description |
|---------|----------|---------------------|------------------|-----------------------------------|-------------|
| **[Dynatrace Remote Configuration](https://docs.dynatrace.com/classic/ingest/bulk-configuration-classic)** | Observability Agent Config | **$0.08/host/hr** (~$58/host/mo) via Dynatrace Platform subscription | **15-day free trial**; full platform access, up to 100 hosts | **$14.2B market cap** (NASDAQ: DT); $1.4B ARR (FY24) | Centrally configure OneAgents & ActiveGates at scale. Host group assignment, network zones, tags, properties. *Limitations*: Excludes Operator-deployed agents, Solaris, containerized ActiveGates. Changes propagate in ≤10 min. |
| **[Datadog Remote Configuration & Fleet Automation](https://docs.datadoghq.com/remote_configuration/)** | Observability Agent Config | **$23/host/mo** (Infrastructure Pro) + **$31/host/mo** (APM) for remote config features | **14-day free trial**; full platform, unlimited hosts/metrics during trial | **$48B market cap** (NASDAQ: DDOG); $2.4B ARR (FY24) | Remotely configure Datadog Agents, SDKs, Pipeline Workers. APM runtime config, Workload Protection, Dynamic Instrumentation, Feature Flags to server-side SDKs. Fleet Automation adds centralized governance, drift correction. *Limitations*: No serverless container managed apps (App Runner, Cloud Run, Azure Container Apps). |
| **[LaunchDarkly](https://launchdarkly.com/)** | Feature Management | **$12/user/mo** (Team, billed annually) — min 5 users = **$60/mo** | **14-day free trial**; all features, up to 5 team members, 100k MAU | **$3.2B valuation** (Series F, 2023); ~$200M ARR (est. 2024) | Feature delivery platform: Release Management (guarded rollouts, auto-rollback), Observability (session replay, errors, logs, traces correlated with flags), Experimentation (A/B), AgentControl (AI model/prompt toggling). SDKs evaluate locally via in-memory cache, global CDN, multi-region streaming. |
| **[Split (Harness FME)](https://developer.harness.io/3k-docs/feature-management-experimentation/getting-started/overview/)** | Feature Management | **$35/seat/mo** (Team, billed annually) — min 5 seats = **$175/mo** | **14-day free trial**; full features, up to 5 seats, 50k monthly tracked keys | **$3.7B valuation** (Harness, 2022); Harness $100M+ ARR | Feature management & experimentation serving 50B+ flags/day to 2B+ users. Local SDK evaluation, streaming architecture (ms latency). Objects: flags, segments, metrics, environments (dev/QA/staging/prod). Part of Harness platform. |
| **[Statsig](https://statsig.com/)** | Feature Management + Analytics | **$150/mo** (Pro, up to 1M events) — **$2.5M events free** on Cloud tier | **Forever Free**: 2M metered events/mo, unlimited flags, experiments, analytics | **$1.1B valuation** (Series C, 2023); ~$50M ARR (est. 2024) | Unified platform: feature flags, experiments, product analytics. Two models: Statsig Cloud (hosted, 2M events free) & Warehouse Native (run in your warehouse, Enterprise). Dynamic configs, parameter stores, scheduled rollouts, stale gate management. |
| **[ConfigCat](https://configcat.com/)** | Feature Management | **€29/mo** (~$31/mo) (Starter, 10M requests) | **Forever Free**: 10M requests/mo, 10 flags, 2 environments, 1 team member, 30-day audit log | **Bootstrapped**, profitable; ~$5M ARR (est. 2024) | Feature flag service with Forever Free tier, web dashboard for non-technical users, Public Management API. Percentage rollouts, user targeting (geo, custom), multi-SDK support. |
| **[Flagsmith (SaaS)](https://www.flagsmith.com/)** | Feature Management + Remote Config | **$45/mo** (Startup, 1M requests) | **Forever Free**: 1M requests/mo, 50 flags, 1 environment, 3 team members, unlimited projects | **$12M Series A** (2022); ~$3M ARR (est. 2024) | Open-source feature flag & remote config platform with SaaS & self-hosted. Remote config = change behavior (not just on/off) via JSON values (theme counts, button colors, nav arrays). |
| **[FleetDM (SaaS)](https://fleetdm.com/)** | Device Fleet Management | **$3/device/mo** (Team, min 50 devices = **$150/mo**) | **Forever Free**: 25 devices, all features including AI profile builder, MCP server, GitOps (fleetctl) | **$25M Series B** (2023); ~$10M ARR (est. 2024) | Open-source device management for macOS, Windows, Linux, NVIDIA, mobile. Fleet 5 adds AI-native: natural-language config profiles (Apple CSP/ADMX), AI skill for Claude/Cursor/Codex/Copilot, native MCP server, visibility into AI tools/agent sessions. |
| **[AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/)** | Device Fleet Management | **Pay-per-use**: Run Command free; State Manager associations **$0.002/hr/managed-instance** (~$1.47/mo/instance) | **AWS Free Tier**: 50 million API requests/mo free (12 months), then pay-per-use | **$2.1T market cap** (NASDAQ: AMZN); AWS $100B+ ARR | AWS-native ops platform with SSM Agent for EC2, on-prem, edge. Run Command, State Manager (config enforcement), Patch Manager, Inventory, Session Manager. Deep IAM & CloudWatch integration. |

---

## 📦 Open-Source GitHub Projects

Sorted by **GitHub_Stars (Descending)** — each badge links to the repo's stargazers page.

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Unleash](https://github.com/Unleash/unleash)** <a href="https://github.com/Unleash/unleash/stargazers"><img src="https://img.shields.io/github/stars/Unleash/unleash?style=social&color=white" alt="Stars" /></a> | 14,377 ⭐ | Largest open-source feature flag platform. SDKs evaluate locally (nanosecond latency), no user data shared, in-memory caching. Progressive rollouts, custom constraints (geo, customer type, telemetry), variants for A/B testing, **Unleash Signals/Actions** for automated rollbacks. Self-hosted or single-tenant private instance. |
| **[GrowthBook](https://github.com/growthbook/growthbook)** <a href="https://github.com/growthbook/growthbook/stargazers"><img src="https://img.shields.io/github/stars/growthbook/growthbook?style=social&color=white" alt="Stars" /></a> | 8,713 ⭐ | Open-source feature flagging & experimentation with self-hosted option. Bayesian & frequentist statistics, visual editor, warehouse-native experimentation. Integrates with Snowflake, BigQuery, Redshift, Postgres, ClickHouse. |
| **[Flagsmith](https://github.com/Flagsmith/flagsmith)** <a href="https://github.com/Flagsmith/flagsmith/stargazers"><img src="https://img.shields.io/github/stars/Flagsmith/flagsmith?style=social&color=white" alt="Stars" /></a> | 10,614 ⭐ | Open-source feature flag & remote config platform. Boolean flags, remote config values (strings, JSON arrays), segments, percentage rollouts. React Native tutorial shows changing theme arrays & button behavior without app store releases. Self-hosted or on-prem. |
| **[FleetDM](https://github.com/fleetdm/fleet)** <a href="https://github.com/fleetdm/fleet/stargazers"><img src="https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white" alt="Stars" /></a> | 7,355 ⭐ | Open-source device management for macOS, Windows, Linux, mobile. GitOps workflows (fleetctl), configuration profiles, policies, software inventory. AI-native features (natural-language profile builder, MCP server) included in free version. |
| **[OpenFeature](https://github.com/open-feature/spec)** <a href="https://github.com/open-feature/spec/stargazers"><img src="https://img.shields.io/github/stars/open-feature/spec?style=social&color=white" alt="Stars" /></a> | 1,310 ⭐ | CNCF incubating specification for vendor-agnostic feature flagging. Standard SDK interface to switch between providers (LaunchDarkly, Unleash, Flagsmith, etc.) without code changes. Multi-language SDKs: Go, Java, JS, Python, .NET, Rust, PHP. |
| **[FeatureProbe](https://github.com/FeatureProbe/FeatureProbe)** <a href="https://github.com/FeatureProbe/FeatureProbe/stargazers"><img src="https://img.shields.io/github/stars/FeatureProbe/FeatureProbe?style=social&color=white" alt="Stars" /></a> | 1,636 ⭐ | Open-source feature management service (Chinese-origin). Feature toggles, gradual rollouts, A/B experiments, real-time config push. Supports Java, Go, Python, Node.js, React, Vue. |
| **[Flagger](https://github.com/fluxcd/flagger)** <a href="https://github.com/fluxcd/flagger/stargazers"><img src="https://img.shields.io/github/stars/fluxcd/flagger?style=social&color=white" alt="Stars" /></a> | 5,444 ⭐ | Progressive delivery operator for Kubernetes. Automates canary, A/B, blue-green deployments using Istio, Linkerd, App Mesh, NGINX. Integrates with Prometheus, Grafana, Flux CD. |
| **[Remco](https://github.com/HeavyHorst/remco)** <a href="https://github.com/HeavyHorst/remco/stargazers"><img src="https://img.shields.io/github/stars/HeavyHorst/remco?style=social&color=white" alt="Stars" /></a> | 423 ⭐ | Lightweight configuration management tool. Template-based config generation from Consul, etcd, Vault, ENV. Supports service discovery, secret management, dynamic reloading. Written in Go. |

### Additional Strong Open-Source Options

- **Chaos Monkey** (Netflix) <a href="https://github.com/Netflix/chaosmonkey/stargazers"><img src="https://img.shields.io/github/stars/Netflix/chaosmonkey?style=social&color=white" alt="Stars" /></a> — 17,315 ⭐ — Resilience engineering tool that randomly terminates instances in production to verify fault tolerance. Not a config tool per se, but relevant for testing remote config changes under failure.

---

## 🏗️ Frameworks for Building Custom Systems

| Use Case | Recommended Tools |
|----------|-------------------|
| **Feature Flagging with Self-Hosting** | **Unleash** (mature, large community, Signals/Actions for automation) or **Flagsmith** (simpler, remote config values, JSON support) |
| **Device Fleet Management** | **FleetDM** (covers macOS, Windows, Linux, mobile with GitOps + AI-assisted config) |
| **Observability Agent Remote Config** | ❌ **No open-source equivalent** to Dynatrace Remote Configuration or Datadog Fleet Automation. Self-hosted stacks (Prometheus, Grafana, OpenTelemetry) require manual config management. |
| **Vendor-Agnostic Feature Flags** | **OpenFeature** (CNCF standard, swap providers without code changes) |
| **Experimentation + Feature Flags** | **GrowthBook** (warehouse-native, Bayesian stats, visual editor) |

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: **name, link, 1–2 sentence description, SaaS or open-source, pricing/free tier details**.
4. Submit **PR** with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Remote agent configuration" spans distinct layers**:
  - **Feature flag platforms** (LaunchDarkly, Unleash) → change application behavior at runtime.
  - **Observability agent configuration** (Dynatrace, Datadog) → manage telemetry agents on hosts.
  - **Device fleet management** (FleetDM, AWS Systems Manager) → configure endpoint devices.
  - **These are not interchangeable** — evaluate which layer you need.
- **Open-source coverage is uneven**:
  - Feature flagging: strong options (Unleash, Flagsmith, GrowthBook, OpenFeature).
  - Device management: FleetDM.
  - **Observability agent remote config: no open-source equivalent** to Dynatrace or Datadog Fleet Automation.
- **Limitations matter**:
  - Dynatrace remote config excludes Operator-deployed agents, Solaris, containerized ActiveGates.
  - Datadog Remote Config excludes serverless container managed apps & container-packaged functions.
  - FleetDM AI features require supported AI assistants (Claude, Cursor, Codex, Copilot).
- **Pricing and tier gating vary**:
  - Statsig Warehouse Native = Enterprise-only.
  - LaunchDarkly guarded rollouts & observability = paid platform.
  - ConfigCat Forever Free tier = generous but advanced features gated.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Remote-Agent-Configuration&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Remote-Agent-Configuration&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Remote-Agent-Configuration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Remote-Agent-Configuration&type=date&legend=top-left)

---

## 🙏 Support

Thank you for exploring **Awesome Remote Agent Configuration**! 🎉

If this list helped you evaluate tools, make a decision, or discover something new — please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to build your own curated list
- 📢 **Sharing** with colleagues and on social media
- ☕ **Buying a coffee** to support ongoing maintenance

[![Sponsor](https://img.shields.io/badge/Sponsor-ishandutta2007-pink?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)

---

<p align="center">
  <strong>Made for platform engineers, SREs, and developers evaluating remote configuration and feature management infrastructure.</strong><br>
  Let's make remote agent configuration more open, auditable, and honestly scoped. 🚀
</p>
