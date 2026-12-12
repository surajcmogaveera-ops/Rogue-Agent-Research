# GRAM (Speakeasy Control Plane) Technical Overview

## 1. Epistemic Scope & Research Framing

This document summarizes a static technical reverse-engineering investigation of the public `speakeasy-api/gram` repository (`https://github.com/speakeasy-api/gram`, inspected at commit `3a92a442`). In keeping with the hackathon epistemic standard (**Observed Facts ≠ Inferred Causality**):

- **Observed:** Source files, Goa API designs, SQL schemas, ClickHouse DDL, Rust/Go/TypeScript implementations, and internal architecture markdown files present in `speakeasy-api/gram`.
- **Reported:** Product positioning, certification claims (e.g., SOC 2 Type II, ISO 27001), and operational intent documented in `README.md` and internal design docs.
- **Inferred:** Architectural properties, causal attribution capabilities, and forensic blind spots derived by tracing data flows across components.
- **Explicit Constraint:** GRAM is **not** a rogue-agent detection platform. It is an enterprise AI/MCP control plane, gateway, runtime, and observability/security governance platform. We evaluate its actual engineering capabilities and limitations objectively in relation to Track 1 (*Rogue agent, acting on its own or steering other agents*).

---

## 2. What GRAM Is

**GRAM**—recently rebranded in product documentation as **Speakeasy Control Plane** while retaining the `speakeasy-api/gram` repository and internal `gram` package/attribute namespaces (`README.md`)—is a full-stack enterprise platform for **connecting, securing, distributing, governing, and observing AI agents, Model Context Protocol (MCP) servers, tools, skills, and managed assistants**.

Across its codebase, GRAM functions simultaneously as:

1. **An MCP Gateway & Hosting Fabric (`server/internal/mcp/`, `server/internal/gateway/`, `server/internal/metamcp/`):** Aggregates OpenAPI-derived tools, serverless TypeScript Functions (`ts-framework/functions/`, `functions/`), remote MCP servers (`server/internal/remotemcp/`), and privately tunneled MCP servers (`tunnel/`, `server/internal/tunneledmcp/`) behind unified MCP endpoints and MetaMCP/Project Gateways.
2. **A Runtime Execution Environment (`server/internal/assistants/`, `agents/runner/`, `server/internal/codemode/`, `agents/code-runner/`):** Runs managed LLM assistants (via OpenRouter / LiteLLM / Anthropic adapters) inside isolated sandboxes, and executes gateway-level sandboxed Python orchestration ("Code Mode") via an ephemeral Monty runtime (`gram-code-runner` / `gram-code-worker`).
3. **An Endpoint Hook & Telemetry Collector (`hooks/`, `server/internal/hooks/`, `server/internal/otel/`, `server/internal/telemetry/`):** Instruments external coding agents (Claude Code, Claude Cowork VM, Cursor, Codex, OpenCode, Pi, Vibe, OpenClaw) using client-side hooks (`agenthooks`), OpenTelemetry (OTel) log/metric ingestion, and transcript upload pipelines.
4. **A Policy, Identity & Risk Governance Plane (`server/internal/authz/`, `server/internal/agentmanagement/`, `server/internal/risk/`, `server/internal/sigint/`):** Enforces RBAC/ABAC and human-delegated agent permissions, inspects prompts and tool calls for secrets (`gitleaks`), PII (`presidio`), prompt injection (`promptinjection` / `llmanalyzer`), destructive tools, and shadow MCP usage, and evaluates conversation-level behavioral signals (`sigint`).

---

## 3. What Problem GRAM Solves

Enterprise organizations adopting AI coding assistants and tool-using agents face four operational problems that GRAM is engineered to address:

| Problem Domain | Enterprise Challenge | GRAM Solution Mechanism | Primary Code Evidence |
| :--- | :--- | :--- | :--- |
| **Fragmented Tool & API Access** | Agents need authenticated access to internal APIs, SaaS vendors, and local/remote MCP servers without raw credential leakage. | Centralizes tool hosting (OpenAPI -> tools, TS Functions, Remote/Tunneled MCP) behind OAuth 2.1, DCR/CIMD, and server-side credential injection. | `server/internal/gateway/security.go`, `server/internal/mcp/serveendpoint.go`, `tunnel/README.md` |
| **Shadow AI & Unmonitored Local Agents** | Developers run local harnesses (Claude Code, Cursor, Codex) that invoke arbitrary MCP servers and leak secrets/PII. | Deploys endpoint hook relays (`hooks/relay/`), Agent Hooks Protocol (`/ahp`), transcript sync (`/transcript`), and OTel ingestion into ClickHouse. | `server/internal/hooks/README.md`, `hooks/relay/runner.go`, `server/internal/risk/scanner.go` |
| **Over-Privileged Agent Credentials** | Long-lived API keys or static service accounts blur human accountability and allow unbounded tool access. | Separates human-only agent administration (`RequireHuman`), owner-bounded delegation ceilings (`delegable.go`), workload identity admission, and per-turn short-lived credentials. | `server/internal/agentmanagement/authorize.go`, `server/internal/assistants/execution_credentials.go` |
| **Lack of Cost, Usage & Risk Visibility** | Organizations lack unified attribution of token spend, tool success/failure, and policy violations across heterogeneous harnesses. | Normalizes gateway, assistant, hook, and provider API telemetry into `telemetry_logs` (`urn:telemetry:...`) and `agent_events` in ClickHouse. | `server/internal/telemetry/README.md`, `server/internal/telemetry/event_urn.go`, `server/clickhouse/schema.sql` |

---

## 4. Supported AI Clients & Ecosystem Integrations

As documented in `README.md`, `hooks/relay/`, and `server/internal/aiintegrations/`:
- **External Harnesses Supported via Hooks / OTel / Proxy:** Claude, Claude Code (and Cowork VM), OpenAI ChatGPT / Codex, Gemini, Cursor, GitHub Copilot, OpenCode, Pi, Vibe, OpenClaw, and arbitrary AHP-compatible harnesses (`POST /ahp`).
- **Model Providers / Gateways:** OpenRouter (`server/internal/thirdparty/openrouter/`), LiteLLM (`server/internal/litellm/`), Anthropic inference (`server/internal/anthropicinference/`).
- **Identity Providers (IdPs):** WorkOS, Okta (`server/internal/oktaapplications/`), Google Workspace, OAuth 2.1 / OIDC / Dynamic Client Registration (DCR) / Client ID Metadata Documents (CIMD), and local `dev-idp` (`dev-idp/`).
- **Operational & Trigger Channels:** Slack (`server/internal/background/triggers/slack.go`), Microsoft Teams (`msteams.go`), GitHub (`github.go`), Linear (`linear.go`), Cron (`schedule_limits.go`), Webhooks (`webhook.go`).

---

## 5. High-Level Relevance to Track 1 Attribution Research

Studying GRAM provides concrete empirical grounding for Track 1 (*Rogue agent, acting on its own or steering other agents*) because GRAM implements **real-world production patterns for agent identity, delegation, tool mediation, and telemetry**. Specifically, GRAM reveals:

1. **Where modern telemetry succeeds:** Separating *who owns an agent* (`owner_user_id`), *who authorized a specific turn* (`authorizer_user_id`), *which agent/workload principal acted* (`authorization.actor.id`), and *which surface/client executed the request* (`acting_surface`, `acting_client_id`, `mcp.client.name`).
2. **Where current production architectures hit hard attribution boundaries:**
   - Single-agent-centric orchestration (GRAM tracks human-to-agent delegation and tool calls, not peer-to-peer agent persuasion or multi-agent semantic steering).
   - Fail-open endpoint hooks (`agenthooks.FailOpen` in `hooks/relay/runner.go`) and asynchronous fire-and-forget ClickHouse telemetry writes (`server/internal/telemetry/README.md`).
   - Reliance on self-reported metadata (`mcp.client.name`) or harness-supplied IDs rather than cryptographically attested reasoning-to-action provenance chains.

See [gram_architecture_analysis.md](./gram_architecture_analysis.md) for the full system topology and [gram_attribution_relevance.md](./gram_attribution_relevance.md) for the Track 1 evaluation.
