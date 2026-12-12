# GRAM Tool and Integration Representation

## 1. Unified Tool Abstraction

GRAM abstracts heterogeneous external APIs, serverless functions, and MCP servers into a **normalized tool and server catalog** stored in PostgreSQL and exposed dynamically through MCP (`tools/list`, `tools/call`) or Code Mode (`search`, `describe`, `call`).

---

## 2. Primary Tool & Integration Primitives

### 2.1 Tool Descriptors & URNs (`server/internal/tools/`, `server/internal/attr/`, `server/internal/urn/`)
Every tool in GRAM is addressed by a canonical URN (`gram.tool.urn`, e.g., `tools:function:<source>:<tool>` or OpenAPI HTTP tool descriptors) and associated with:
- **Project & Organization Ownership:** `organization_id`, `project_id`, `deployment_id`.
- **JSON Schema Contract:** Validated input schemas (`inputSchema`) and optional MCP `ToolAnnotations` (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).
- **Environment & Security Bindings:** Declared environment variables mapped to OpenAPI security schemes (`server/internal/gateway/security.go`) or function runtime variables (`ts-framework/functions/src/framework.ts`).

### 2.2 OpenAPI-to-Tool Compilation (`server/internal/openapi/`, `server/internal/gateway/`)
- OpenAPI documents uploaded during a deployment (`server/internal/deployments/`) are parsed into `HTTPToolCallPlan` and `ToolDescriptor` records.
- Each tool stores target method, URL template, path/query/header parameter ownership (`owned_parameters.go`), security schemes (`apiKey`, `http` bearer/basic, OAuth), and response filtering rules (`filtering.go`).
- At call time, `gateway.Proxy` (`server/internal/gateway/proxy.go`) constructs the outbound HTTP request purely from the stored plan—the agent supplies only declared tool arguments, never arbitrary URLs or upstream secrets.

### 2.3 Serverless Functions (`ts-framework/functions/`, `functions/`)
Authors define custom TypeScript tools using `Gram.tool({ name, description, inputSchema, annotations, tags, meta, execute })` (`ts-framework/functions/src/framework.ts`):
- Input schemas are declared using `zod` (`zod/mini`) and compiled into a `ManifestTool` JSON artifact.
- `annotations` directly map to MCP behavioral hints (`destructiveHint`, `readOnlyHint`), which downstream scanners and UI surfaces can inspect.
- Supports MCP Apps / UI resource linking via `meta["ui/resourceUri"]` (`SEP-1865`).

### 2.4 Toolsets & MCP Servers (`server/internal/toolsets/`, `server/internal/mcpservers/`)
Tools are grouped into **Toolsets**, which are published as **MCP Servers** (`mcp_servers` table). An `mcp_server` row binds to one of four backing origins (`server/internal/mcp/serveendpoint.go`):
1. **Hosted (`ToolsetID`):** Built-in OpenAPI tools and/or GRAM Functions.
2. **Remote (`RemoteMcpServerID`):** An external HTTP/SSE/Streamable-HTTP MCP server proxied by GRAM (`server/internal/remotemcp/proxy/`), with optional custom header overrides and OAuth token exchange (`remotesessions/`).
3. **Tunneled (`TunneledMcpServerID`):** A private MCP server behind a customer firewall reached via `tunnel-agent` -> `tunnel-gateway` (`tunnel/README.md`).
4. **Unproxied / Shadow Discovery (`unproxiedmcp/`, `shadowmcp/`):** External MCP servers observed on developer machines via endpoint hooks (`hooks/relay/mcp_inventory.go`) and classified against approved allowlists or blocked lists.

### 2.5 MetaMCP, Project Gateways & Agent Gateways (`server/internal/metamcp/`, `server/internal/agentgateway/`)
To prevent context-window bloat and enforce centralized governance, GRAM aggregates multiple `mcp_servers` into virtual gateway endpoints:
- **MetaMCP Server (`meta_mcp_servers`):** Curated gateway combining multiple hosted, remote, and tunneled member servers (`membership.go`) with per-member tool filtering (`server/internal/mcp/toolfilter/`) and discovery mode selection:
  - *Direct / Full list*
  - *Progressive discovery* (meta-tools / search-before-call)
  - *Code Mode* (`server/internal/codemode/`): Exposes `execute_code` backed by `search`, `describe`, `call`, `servers`, `connect` Python callbacks.
- **Agent Gateway (`server/internal/agentgateway/gatewayid.go`):** Synthetic per-agent virtual gateway whose deterministic UUID (`uuid.NewSHA1(gatewayNamespace, agentID[:])`) groups telemetry and session records per agent without a backing `meta_mcp_servers` row.

---

## 3. Tool Provenance & Identity Tagging

When a tool executes through GRAM's MCP layer, several layers of provenance metadata are attached (`server/internal/mcp/toolcall_events.go`, `server/internal/risk/scanner.go`):
- **Shadow MCP Detection Marker:** When enabled, the MCP server injects an `x-gram-toolset-id` constant into tool schemas so endpoint hooks can verify whether a local tool call belongs to an approved GRAM-hosted server (`server/internal/risk/scanner.go`).
- **Toolset / Server Attribution:** Every mediated call stamps `gram.tool.urn`, `gram.tool.name`, `gram.toolset.slug`, `gram.mcp_server.id`, and `gram.meta_mcp_server.id` (`toolcall_events.go`).
- **Sanitization & Truncation:** Tool schemas and outputs pass through sanitization (`server/internal/tools/sanitization.go`) and bounded truncation (e.g., 1 MiB per Code Mode helper result, spill-to-file `tool-results/` in `agents/runner/src/runtime.rs`).

---

## 4. Analytical Takeaway for Track 1

GRAM treats **tools as declarative, schema-bound capabilities** rather than arbitrary shell access—*except* inside managed assistant `bun_run` (`agents/runner/src/tools/bun_run.rs`) or external coding harnesses (`Bash`, `Write`, `Edit` observed via hooks). Critically, while GRAM cleanly distinguishes **which tool** ran (`gram.tool.urn`) and **which downstream server** handled it (`gram.tool_call.source`), tool descriptors themselves do **not** encode higher-level causal intent or cross-agent delegation chains; those must be inferred from session/trace context.
