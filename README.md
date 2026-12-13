# Awesome-Remote-Agent-Configuration

# Top Remote Agent Configuration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Feature Flags, Remote Config & Fleet-Wide Agent Management*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Remote Agent Configuration**. These tools let teams change the behavior of deployed software—feature flags, runtime configs, and agent settings—without redeploying code or touching individual hosts. The category spans feature management platforms (LaunchDarkly, Unleash), observability agent configuration (Dynatrace, Datadog), and device fleet management (FleetDM, AWS Systems Manager).

**Examples** include Dynatrace Remote Configuration, Datadog Remote Configuration, LaunchDarkly, Statsig, Split (Harness FME), ConfigCat, Flagsmith, Unleash, FleetDM, AWS Systems Manager, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a strong open-source presence at the *feature flag* layer. **Unleash** is the largest open-source feature flag platform with a self-hosted option . **Flagsmith** offers open-source feature flags with self-hosted deployment . **FleetDM** is an open-source device management platform for macOS, Windows, Linux, and mobile . The gap versus SaaS is depth: no open-source project matches Dynatrace's observability agent configuration  or Datadog's Fleet Automation capabilities , and feature flag platforms like LaunchDarkly offer observability and experimentation integration that open-source tools approximate but do not fully replicate .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Remote Configuration Management](https://docs.dynatrace.com/classic/ingest/bulk-configuration-classic)**  
  Centrally configure OneAgents and ActiveGates at scale from the Deployment Status page or API. Supports host group assignment, network zone assignment, tag assignment, and property assignment for OneAgents; ActiveGate group and network zone assignment for ActiveGates. **Limitations**: Does not work with OneAgent deployed via Dynatrace Operator, application-only OneAgents, Solaris, or containerized ActiveGates. Changes may take up to 10 minutes to reflect .

- **[Datadog Remote Configuration & Fleet Automation](https://docs.datadoghq.com/remote_configuration/)**  
  Remotely configure Datadog Agents, SDKs, and Observability Pipelines Workers. Supported features include APM runtime configuration (trace sampling, log injection), Workload Protection rule deployment, Dynamic Instrumentation, and Feature Flag delivery to server-side SDKs. Fleet Automation adds centralized Agent governance, integration config deployment, tag management, and configuration policies to correct drift. **Limitations**: Does not support serverless container managed apps (App Runner, Azure Container Apps, Cloud Run) or container-packaged functions .

- **[LaunchDarkly](https://launchdarkly.com/)**  
  Feature delivery platform with four interconnected pillars: Release Management (guarded rollouts with automatic rollback), Observability (session replay, errors, logs, traces correlated with flag states), Experimentation (A/B testing), and AgentControl for AI model/prompt toggling. SDKs evaluate flags locally via in-memory cache with fallback values, using a global CDN and multi-region streaming for real-time updates .

- **[Statsig](https://statsig.com/)**  
  Unified platform for feature flags, experiments, and product analytics. Offers two models: **Statsig Cloud** (hosted, 2M metered events free) and **Statsig Warehouse Native** (run Stats Engine in your own warehouse, Enterprise only). Feature management includes dynamic configs, parameter stores, scheduled rollouts, and stale gate management .

- **[Split (Harness FME)](https://developer.harness.io/3k-docs/feature-management-experimentation/getting-started/overview/)**  
  Feature management and experimentation platform serving 50B+ flags to 2B+ end users daily. SDKs evaluate locally without sending user data externally; streaming architecture pushes changes in milliseconds. Objects include feature flags, segments (targeting lists), metrics, and environments (dev/QA/staging/prod) .

- **[ConfigCat](https://configcat.com/)**  
  Feature flag service with a Forever Free tier, web dashboard for non-technical users, and Public Management API for automation. Supports percentage rollouts, user targeting by attributes (geo-location, custom criteria), and multiple SDKs across tech stacks .

- **[Flagsmith](https://www.flagsmith.com/)**  
  Open-source feature flag and remote config platform with SaaS and self-hosted options. Remote config allows changing feature behavior (not just on/off) without deployment—e.g., adjusting theme counts, button colors, or navigation arrays via JSON values .

- **[FleetDM](https://fleetdm.com/)**  
  Open-source device management platform for macOS, Windows, Linux, NVIDIA, and mobile devices. **Fleet 5** adds AI-native capabilities: natural-language configuration profile generation (Apple and Windows CSP/ADMX), AI skill for Claude/Cursor/Codex/Copilot, native MCP server for device context, and visibility into AI tools and agent sessions on hosts. Free version includes these features .

- **[AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/)**  
  AWS-native operations platform with SSM Agent for managing EC2 instances, on-premises servers, and edge devices. Includes Run Command for remote execution, State Manager for configuration enforcement, Patch Manager, Inventory, and Session Manager. Deeply integrated with AWS IAM and CloudWatch.

## Open-Source GitHub Projects

- **[Unleash](https://github.com/Unleash/unleash)**  
  The largest open-source feature flag platform. SDKs evaluate flags locally (nanosecond latency), no user data shared with the server, and in-memory caching for resilience. Supports progressive rollouts, custom constraints (geo, customer type, telemetry), variants for A/B testing, and **Unleash Signals/Actions** for automated rollbacks based on telemetry. Self-hosted in your data center or as a single-tenant private instance .

- **[Flagsmith (self-hosted)](https://github.com/Flagsmith/flagsmith)**  
  Open-source feature flag and remote config platform with flexible deployment (self-hosted or on-prem). Supports boolean flags, remote config values (strings, JSON arrays), segments, and percentage rollouts. The React Native tutorial demonstrates changing theme arrays and button behavior without app store releases .

### Additional Strong Open-Source Options

- **FleetDM (open-source core)** — The open-source device management platform behind Fleet 5. Manages macOS, Windows, Linux, and mobile devices with GitOps workflows (fleetctl), configuration profiles, policies, and software inventory. The AI-native features (natural-language profile builder, MCP server) are included in the free version .
- **OpenFeature** — CNCF incubating specification for vendor-agnostic feature flagging. Provides a standard SDK interface so applications can switch between flag providers (LaunchDarkly, Unleash, Flagsmith, etc.) without code changes.
- **GrowthBook** — Open-source feature flagging and experimentation platform with a self-hosted option; supports Bayesian and frequentist statistics, visual editor, and warehouse-native experimentation.

**Frameworks for building custom systems**: For **feature flagging with self-hosting**, **Unleash** (mature, large community, Signals/Actions for automation) or **Flagsmith** (simpler, remote config values) are the primary choices . For **device fleet management**, **FleetDM** covers macOS, Windows, Linux, and mobile with GitOps workflows and AI-assisted configuration . For **observability agent configuration**, no open-source equivalent exists to Dynatrace's remote configuration or Datadog's Fleet Automation—self-hosted observability stacks (Prometheus, Grafana, OpenTelemetry) require manual configuration management rather than centralized remote agent control.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Remote agent configuration" spans distinct layers**: Feature flag platforms (LaunchDarkly, Unleash) change application behavior at runtime. Observability agent configuration (Dynatrace, Datadog) manages telemetry agents on hosts. Device fleet management (FleetDM, AWS Systems Manager) configures endpoint devices. These are not interchangeable—evaluate which layer you need.
- **Open-source coverage is uneven**: Feature flagging has strong open-source options (Unleash, Flagsmith, GrowthBook). Device management has FleetDM. **Observability agent remote configuration has no open-source equivalent** to Dynatrace or Datadog's Fleet Automation .
- **Limitations matter**: Dynatrace remote configuration excludes Operator-deployed agents, Solaris, and containerized ActiveGates . Datadog Remote Configuration excludes serverless container managed apps and container-packaged functions . FleetDM's AI features require supported AI assistants (Claude, Cursor, Codex, Copilot) .
- **Pricing and tier gating vary**: Statsig Warehouse Native is Enterprise-only . LaunchDarkly's guarded rollouts and observability features are part of its paid platform . ConfigCat offers a Forever Free tier but advanced features may be gated .

---

**Made for platform engineers, SREs, and developers evaluating remote configuration and feature management infrastructure.**  
Let's make remote agent configuration more open, auditable, and honestly scoped.
