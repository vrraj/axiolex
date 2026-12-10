# Axiolex

[![PyPI - Version](https://img.shields.io/pypi/v/axiolex?color=blue&logo=pypi&logoColor=white)](https://pypi.org/project/axiolex/)
[![npm - Version](https://img.shields.io/npm/v/@axiolex/mcp-gateway?color=blue&logo=npm&logoColor=white)](https://www.npmjs.com/package/@axiolex/mcp-gateway)
[![GitHub Release](https://img.shields.io/github/v/release/vrraj/axiolex?label=github%20release&color=orange&logo=github)](https://github.com/vrraj/axiolex/releases)
![CI Status](https://github.com/vrraj/axiolex/actions/workflows/ci.yml/badge.svg)

> **Centralized tool discovery and execution gateway for AI clients, coding tools, enterprise applications, copilots, and agents.**

Axiolex connects **MCP tools, A2A agent skills, REST APIs, and internal enterprise services** through a shared catalog and execution layer. **Claude Desktop, Cursor, Codex, Microsoft Copilot, enterprise applications, and custom agents** can access relevant capabilities without configuring every downstream provider, endpoint, or credential directly.

* **Unified Tool Catalog:** index MCP tools, A2A skills, REST APIs, and local/internal tools in one searchable catalog.
* **Intent-Driven Discovery:** rank the Top-K relevant tools using BM25S and optional ColBERT, with namespace-based business-domain scoping.
* **Normalized Execution:** use one `execute(tool_id, arguments)` contract while Axiolex handles transport, endpoint resolution, authentication, and response normalization.
* **Enterprise Provider Integration:** connect MCP servers and A2A agents directly; REST-based providers integrate through MCP adapters (included example: `atlassian_rest_to_mcp` Jira adapter).
* **Flexible Access:** Python **SDK** (`pip install axiolex`), REST API, and MCP access — including the stdio **MCP gateway proxy** via `npx` ([`@axiolex/mcp-gateway`](https://www.npmjs.com/package/@axiolex/mcp-gateway)) for Claude Desktop and Cursor integration.
* **Bearer-Token Protection:** static deployments protect the dashboard, REST API, and MCP endpoint with `Authorization: Bearer <token>`; browser operators sign in once at `/login` using the configured token.
* **Management Dashboard:** configure providers, namespaces, credentials, retrieval settings, and test discovery and execution from the web UI.

> **Get started:** [Install & Quick Start](#install--quick-start)

## Why Axiolex?

As tool catalogs grow, loading every tool definition into every AI client becomes expensive and difficult to manage.

Anthropic documented a five-server setup with **58 tools consuming ~55K tokens before the conversation starts**, with **Jira alone accounting for ~17K tokens** in that example. [Anthropic: Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use)

Whether for a **power user connecting multiple MCP servers** or an **enterprise team exposing internal tools and services to AI agents and applications**, Axiolex provides:

* **Relevant tools only:** a small ranked Top-K set instead of the full catalog.
* **Focused tool selection:** fewer competing capabilities for the LLM to evaluate.
* **Centralized integration:** connect providers once rather than maintaining them across individual clients and applications.
* **Governed execution:** normalize stdio, HTTP, and A2A behind one gateway with server-side authentication and audit logging; REST-only systems integrate through MCP adapters.
* **Observability:** per-provider reachability and execution health tracked continuously, surfaced in discovery responses and a dedicated status view so agents avoid unhealthy execution paths.

### Axiolex in Action

<table style="width:100%; border:none; table-layout:fixed;">
  <tr>
    <td width="50%" align="center" valign="top" style="border:none; padding:8px;">
      <strong>Claude — semiconductor supply chain query</strong>
      <br><sub>Claude using Axiolex to discover and execute tools for a semiconductor request.</sub>
      <br><br>
      <a href="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-claude-supply-chain-tools.png" target="_blank"><img src="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-claude-supply-chain-tools.png" width="100%" /></a>
    </td>
    <td width="50%" align="center" valign="top" style="border:none; padding:8px;">
      <strong>Unified tool catalog</strong>
      <br><sub>MCP, A2A, REST-backed, and internal tools from Anistroph, Aina-Veris, Jira, and Tavily.</sub>
      <br><br>
      <a href="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-webui-tool-catalog-a2a.png" target="_blank"><img src="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-webui-tool-catalog-a2a.png" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top" style="border:none; padding:8px;">
      <strong>Codex — creating a Jira ticket</strong>
      <br><sub>Codex discovers a Jira tool, creates the ticket, returns the linked result.</sub>
      <br><br>
      <a href="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-codex-jira-tools.png" target="_blank"><img src="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-codex-jira-tools.png" width="100%" /></a>
    </td>
    <td width="50%" align="center" valign="top" style="border:none; padding:8px;">
      <strong>Architecture overview</strong>
      <br><sub>One discovery and execution layer across MCP, A2A, REST, and internal tools.</sub>
      <br><br>
      <a href="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-architecture.png" target="_blank"><img src="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-architecture.png" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top" style="border:none; padding:8px;">
      <strong>Discovery UI with namespace scoping</strong>
      <br><sub>Namespace scoping, Top-K, BM25S/ColBERT weighting, tunable retrieval.</sub>
      <br><br>
      <a href="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-webui-discover.png" target="_blank"><img src="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-webui-discover.png" width="100%" /></a>
    </td>
    <td width="50%" align="center" valign="top" style="border:none; padding:8px;">
      <strong>Provider registration</strong>
      <br><sub>Encrypted credentials, namespace assignment, multiple auth types.</sub>
      <br><br>
      <a href="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-webui-MCP-A2A-REST-provider.png" target="_blank"><img src="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-webui-MCP-A2A-REST-provider.png" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top" style="border:none; padding:8px;">
      <strong>Provider availability &amp; status</strong>
      <br><sub>Per-provider reachability, indexed coverage, and last-checked status for MCP and A2A providers.</sub>
      <br><br>
      <a href="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-mcp-a2a-rest-provider-availability.png" target="_blank"><img src="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-mcp-a2a-rest-provider-availability.png" width="100%" /></a>
    </td>
    <td width="50%" align="center" valign="top" style="border:none; padding:8px;">
    </td>
  </tr>
</table>

## Integration Surfaces

Axiolex exposes one catalog and execution layer through three integration
surfaces: the **Python SDK** for Python applications and workflows, the **REST
API** for language-agnostic applications and services, and the **MCP endpoint**
for AI clients and agents. Each surface can list namespaces, discover a small
ranked set of relevant tools, and execute a selected tool; Axiolex handles the
downstream provider, transport, and credentials.

### How AI Agents Can Access Axiolex

Claude Desktop, Codex, Cursor, and other MCP-compatible agents connect to the
Axiolex MCP endpoint. They receive only the Axiolex discovery and execution
tools—not the full provider catalog or any downstream service credentials.
Agents first call `axiolex_discover_tools(...)`, then call
`axiolex_execute_tool(...)` for the selected result.

Use Streamable HTTP when the client supports it. For stdio-only clients, use
the [`@axiolex/mcp-gateway`](https://www.npmjs.com/package/@axiolex/mcp-gateway)
proxy to bridge stdio MCP to the Axiolex HTTP endpoint. Configure the Axiolex
endpoint, and, when static authentication is enabled, provide the Axiolex
bearer token through the client or its approved secret-management mechanism.
The gateway reads that token from `AXIOLEX_BEARER_TOKEN` and forwards it as an
`Authorization: Bearer` header. Direct HTTP MCP clients should configure the
same header using their own supported secret mechanism.
Do not put downstream provider API keys in an agent configuration.

Client-specific configuration is available for
[Claude](docs/claude-axiolex.md), [Cursor](docs/cursor-axiolex.md), and
[Codex](docs/codex-axiolex.md); the detailed [Integration Surfaces & Client
Access](#integration-surfaces--client-access) section covers all three access
methods.


## Access & Security

Axiolex separates **client access to the Axiolex service** from **Axiolex
access to downstream providers**. Provider credentials stay server-side; the
inbound side is controlled by `AXIOLEX_AUTH_MODE`:

| `AXIOLEX_AUTH_MODE` | Where the server may bind | Client access | Intended use |
|---|---|---|---|
| `off` (default) | Loopback only — enforced at startup | No client authentication | Local development |
| `static` | Any interface | One shared bearer token | LAN demos, service-to-service |
| `external` | Behind a declared trusted gateway | Delegated to the gateway | Enterprise deployment |

The server **fails closed at startup**: `off` with a non-loopback bind,
`static` with a missing or weak `AXIOLEX_API_BEARER_TOKEN`, or `external`
without a declared `AXIOLEX_EXTERNAL_AUTH_GATEWAY`, refuses to start.
Exposing Axiolex on a network therefore requires choosing `static` or
`external`.

In `static` mode the operator sets one shared token in `.env`
(`AXIOLEX_API_BEARER_TOKEN`), and each access surface presents it differently:

- **Browser** — paste the token once at `/login`; the server returns an
  HttpOnly session cookie (with a CSRF token for state-changing requests).
  Unauthenticated browser navigations redirect to `/login`, while API and MCP
  clients keep a `401` + `WWW-Authenticate: Bearer` response.
- **MCP agents** (`npx @axiolex/mcp-gateway`, Claude, Cursor, Codex) — set
  `AXIOLEX_BEARER_TOKEN` in the client's `env` block; the gateway forwards it
  as an `Authorization: Bearer` header per request.
- **REST API / Python SDK** — send `Authorization: Bearer <token>` directly,
  or pass `bearer_token=` to `Axiolex`.

Sessions are held in memory with a configurable lifetime and are cleared on
server restart; failed sign-ins are rate-limited per client. The token is
validated for strength at startup and never exposed to application handlers.

See [SECURITY.md](SECURITY.md) for enterprise gateway guidance, token
handling, and the full inbound-security model.


## Axiolex Tool Catalog

Axiolex organizes tools, MCP services, A2A endpoints, and internal services by business domain so discovery can be scoped to the parts of the enterprise relevant to a user query or application request.

| User query | Search scope |
| --- | --- |
| "Show which business units have the largest variance between forecast and actual revenue." | Finance |
| "Check whether the Acme Inc NDA covers product evaluation." | Legal |
| "What health insurance options are available for dependents?" | HR Employee Services |
| "Find production DDR5 components with at least 24 Gb density that support 55°C, then rank them by predicted four-week supply risk." | Supply Chain |
| "Which deals expected to close this quarter are still waiting for contract approval?" | Sales + Legal |

A calling application or AI client can use **single-scope discovery**, **multi-scope discovery**, or **full-catalog discovery**, depending on the request.

> Axiolex represents these search scopes as **namespaces**, such as `finance`, `legal`, `sales`, `hr.recruiting`, `hr.employee_services`, and `supply_chain`. A request can search one namespace, multiple namespaces, or the full catalog.


## How AI Clients and Applications Use Axiolex

Applications and AI clients discover and execute tools dynamically using query intent and optional namespace scoping.

```text
User Request --> Query Intent + Optional Scope --> axiolex_discover_tools() --> Top-K Relevant Tools
```

### Access surfaces

The same Axiolex catalog, discovery engine, and execution layer are available through:

* **MCP tools:** `list_namespaces()`, `axiolex_discover_tools()`, `axiolex_execute_tool()`
* **REST API:** `POST /discover`, `POST /execute`
* **Python SDK:**

```python
results = client.discover(
    query="contract approval status",
    namespaces=["legal"],
    top_k=7,
)
```

### Integration patterns

**Enterprise applications:** custom applications can control their own orchestration and use Axiolex for discovery and execution.

**AI clients and agents:** Claude Desktop, Cursor, Codex, copilots, and custom agents can discover and execute tools without loading the full enterprise tool inventory into the client.

**Full-catalog discovery:** when a workflow needs to search across all available domains, omit the namespace filter.

```python
results = client.discover(
    query="analyze supplier lead-time risk for MICRON_HBM3E in Q4 2026",
)
```

### Retrieval guidance

**Multi-domain scoping:** search multiple namespaces when one request spans related business areas.

```python
results = client.discover(
    query="deals waiting for contract approval",
    namespaces=["sales", "legal"],
)
```

**Compound requests:** when a prompt contains distinct tasks, the calling LLM or application can decompose it into focused discovery queries.

```text
"Show open HR roles and summarize Q3 revenue variance"
       ├──> discover("open engineering roles", namespaces=["hr"])
       └──> discover("Q3 revenue variance", namespaces=["finance"])
```

**Query expansion:** conversational requests can be translated into more retrieval-specific intent before discovery.

```text
"How is Apple doing lately?"
       ↓
"Apple AAPL recent stock price performance and market data"
       ↓
axiolex_discover_tools(...)
```

Axiolex ranks the query it receives; it does not rewrite, expand, decompose, or orchestrate the request. Execution sequencing also remains with the caller, including workflows such as `discover → execute → discover`.

For details on catalog synchronization, `tools/list_changed`, and discovery evaluation, see the [Technical Architecture](docs/technical_architecture.md).


## Unified Tool Execution: One Contract, Any Transport

Axiolex executes discovered tools through a single contract:

```text
execute(tool_id, arguments)
```

The caller does not manage downstream endpoints, authentication, or transport mechanics. Axiolex resolves them server-side and returns a normalized response shape:

```json
{ "content": [], "is_error": false }
```

Axiolex currently supports **MCP Streamable HTTP, MCP stdio, and A2A** directly. REST-only enterprise systems can participate through adapters that expose them through a supported execution path.

### Protocol and provider normalization

| Aspect | MCP Streamable HTTP | MCP stdio | A2A |
| --- | --- | --- | --- |
| Discovery | `tools/list` over MCP session | `tools/list` over subprocess stdio | GET `/.well-known/agent-card.json` |
| Catalog unit | MCP tool with `inputSchema` | MCP tool with `inputSchema` | A2A skill mapped to tool with `prompt` input |
| Execution | `tools/call` over HTTP/SSE | `tools/call` over stdio pipes | JSON-RPC 2.0 `SendMessage` |
| Required header | `Mcp-Session-Id` | — | `A2A-Version: 1.0` |
| Session | Stateful | Stateful | Stateless |
| Response | `CallToolResult` with `content[]` | `CallToolResult` with `content[]` | `Task` with `artifacts[].parts[].text` |
| Arguments | Structured key-value matching schema | Structured key-value matching schema | Natural-language `prompt` as text part |
| Execution mode | Synchronous | Synchronous | Synchronous within `UPSTREAM_TIMEOUT` |

The caller sees the same Axiolex execution contract regardless of the underlying protocol.

### Provider configuration examples

Configure remote MCP servers, A2A agents, and local stdio MCP servers in `source_files/mcp_providers.yaml`:

```yaml
# 1. Remote MCP server
- id: tavily_mcp
  name: Tavily
  transport: streamable-http
  endpoint: https://mcp.tavily.com/mcp
  auth:
    type: api_key
    key_param: tavilyApiKey
    secret_env: TAVILY_API_KEY
  enabled: true
  namespaces: ["research.web"]

# 2. A2A agent
- id: veris_finance_a2a
  name: Veris Finance Research
  transport: a2a
  endpoint: http://localhost:8100/agents/veris-finance-research-agent/
  auth:
    type: none
  enabled: true
  namespaces: ["veris.research"]

# 3. REST-only enterprise system via stdio MCP adapter
- id: jira
  name: Jira
  transport: stdio
  command: python
  args: ["stdio_servers/jira/atlassian_rest_to_mcp.py"]
  auth:
    type: basic
    key_param: api_key
    secret_env: JIRA_API_TOKEN
    username: ${JIRA_USERNAME}
  enabled: true
  namespaces: ["product_management"]
```

The Jira example uses the **`atlassian_rest_to_mcp` adapter** to expose a REST-only enterprise system through the same Axiolex discovery and execution path. The same adapter pattern can be used for other REST-based systems.

### End-to-end example

```python
from axiolex import Axiolex

client = Axiolex("http://localhost:9700")

# Discover
tools = client.discover("financial research on Nvidia", top_k=5)

# Execute
result = client.execute(
    "veris_finance_a2a:financial_research",
    {"prompt": "What was Nvidia revenue in 2024?"}
)

for item in result["result"]["content"]:
    print(item["text"])
```

A2A execution is currently synchronous: Axiolex sends the request, waits within the configured timeout, and returns a normalized response. Long-running asynchronous task workflows are a future extension.

For full architecture details, see [docs/technical_architecture.md](docs/technical_architecture.md) and [docs/api-reference.md](docs/api-reference.md).


## Integration Surfaces & Client Access

Applications and AI clients access Axiolex through three front-door surfaces. All three use the same catalog, discovery engine, and execution layer.

```text
Python application  ──►  Python SDK  ──┐
                                       │
HTTP application    ──►  REST API   ──┼──►  Axiolex Server  ──►  Catalog, Discovery & Execution
                                       │
AI client / agent   ──►  MCP Server ──┘
```

### Access options

| Capability | Python SDK | REST API | MCP Interface |
| --- | --- | --- | --- |
| List namespaces | `client.list_namespaces()` | `GET /namespaces` | `list_namespaces()` |
| Discover tools | `client.discover(...)` | `POST /discover` | `axiolex_discover_tools(...)` |
| Execute tool | `client.execute(...)` | `POST /execute` | `axiolex_execute_tool(...)` |

### Python SDK

For Python applications, orchestration pipelines, and batch workflows.

```python
from axiolex import Axiolex

client = Axiolex("http://localhost:9700")

tools = client.discover(
    "get stock earnings",
    namespaces=["finance"],
    top_k=5,
)

result = client.execute(
    tools["tools"][0]["tool_id"],
    {"symbol": "AAPL"},
)
```

The PyPI package is a thin HTTP client — no Redis, ColBERT, or server-side ML dependencies are required on the client.

### REST API

Language-agnostic access for enterprise applications, microservices, and non-Python clients.

```bash
curl -X POST http://localhost:9700/discover \
  -H "Content-Type: application/json" \
  -d '{"query": "contract approval status", "namespaces": ["legal"]}'
```

### MCP interface

Claude Desktop, Cursor, Codex, and compatible AI clients can connect directly to Axiolex through MCP.

**Streamable HTTP:**

```json
{
  "mcpServers": {
    "axiolex": {
      "url": "http://localhost:9700/mcp"
    }
  }
}
```

For clients requiring stdio, use the **`@axiolex/mcp-gateway`** proxy:

```json
{
  "mcpServers": {
    "axiolex": {
      "command": "npx",
      "args": [
        "-y",
        "@axiolex/mcp-gateway",
        "--endpoint",
        "http://localhost:9700/mcp"
      ]
    }
  }
}
```

The proxy is available through `npx` and requires no local Axiolex Python installation.
In static authentication mode, set `AXIOLEX_BEARER_TOKEN` in the proxy process
environment so it can send the Axiolex bearer token upstream. The token is for
access to Axiolex only; provider API keys stay server-side.

### Control plane boundary

Provider registration, namespace management, index refreshes, and credential configuration are administrative functions managed through the **Axiolex Web UI, REST administration endpoints, or CLI** rather than client-facing discovery and execution interfaces.


## Runtime Health for Tool Discovery

Axiolex keeps AI tool discovery aligned with runtime execution health, so MCP tools and A2A skills reflect what can actually execute.

- **MCP / A2A reachability**: tracks whether servers, agents, and connected services are available.
- **Tool / skill execution health**: execution failures immediately update affected tool or skill status.
- **Discovery awareness**: AI clients receive current status and can avoid unhealthy execution paths.
- **Operational status view**: shows service health, indexed tools/skills, and runtime status in one place.

Goal: keep tool and skill discovery synchronized with runtime health.

![Axiolex provider availability and status](https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-mcp-a2a-rest-provider-availability.png)

## Namespace Model

Namespaces organize tools by business domain and define which capabilities are eligible for discovery when a scope is supplied.

| Namespace | Capability area |
| --- | --- |
| `finance` | Financial planning, forecasting, reporting, revenue, costs, and related finance capabilities |
| `legal` | Contracts, agreements, legal review, and related legal capabilities |
| `sales` | Opportunities, accounts, pipeline, and related sales capabilities |
| `hr.recruiting` | Recruiting, open roles, candidates, requisitions, and hiring workflows |
| `hr.employee_services` | Benefits, insurance, leave, compensation, payroll, and employee support |
| `supply_chain` | Suppliers, procurement, inventory, logistics, and related supply-chain capabilities |

A tool can belong to **multiple namespaces**. A request can search one namespace, multiple namespaces, or the full catalog. When namespaces are supplied, they form a hard discovery boundary; only tools within those scopes are eligible for ranking.

```text
User Request
     ↓
Query Intent + Optional Namespace Scope
     ↓
Eligible Tool Set
     ↓
BM25S + Optional ColBERT
     ↓
Ranked Top-K Tools
     ↓
Application / AI Client
```

The calling application, LLM, or orchestrator decides which returned tools are added to model context or executed.

### Multi-domain and multi-step requests

For a request spanning multiple domains, the caller can either search multiple namespaces together or decompose the request into focused discovery calls.

```text
"Show open orders from Acme for HBM3E memory
and check whether Acme is covered under a current NDA."
                    ↓
            LLM / Orchestrator
                    ↓
"Find open Acme orders for HBM3E memory"
    → sales
    → axiolex_discover_tools(...)

"Check current NDA coverage for Acme"
    → legal
    → axiolex_discover_tools(...)
```

Conversational requests can also be expanded into more retrieval-specific intent before discovery.

**Axiolex does not rewrite, decompose, or orchestrate the request itself.** It ranks tools against the query and namespace scope it receives. Execution sequencing also remains with the caller, including workflows such as `discover → execute → discover`.


## Retrieval Engine & Schema Contracts

Axiolex ranks tools within the eligible namespace scope using **BM25S lexical retrieval** with optional **ColBERT semantic retrieval**, returning a normalized relevance score from `0.0` to `1.0`.

```text
Query Intent
    ↓
Namespace Scope
    ↓
BM25S + Optional ColBERT
    ↓
Ranked Top-K Tools
```

Retrieval mode, ranking weights, and ColBERT configuration are deployment settings. See the [API Reference](docs/api-reference.md) for tuning details.

### Discovery result contract

`axiolex_discover_tools()` and `POST /discover` return execution-ready tool specifications with runtime metadata, input schemas, and relevance scores.

```json
{
  "query": "market quote",
  "tools": [
    {
      "tool_id": "aina_markets:get_stock_quote",
      "name": "get_stock_quote",
      "description": "Get the latest stock quote (current price) for a single symbol.",
      "params": {
        "symbol": { "type": "string", "description": "A single US stock ticker symbol." }
      },
      "inputSchema": {
        "type": "object",
        "properties": {
          "symbol": { "type": "string" }
        }
      },
      "endpoint": "http://localhost:9001/mcp",
      "transport": "streamable-http",
      "provider": "aina_markets",
      "namespaces": ["finance.market_data"],
      "rank": 1,
      "relevance_score": 0.63,
      "bm25_score": 1.46,
      "colbert_score": 20.78,
      "hybrid_score": 0.63
    }
  ],
  "count": 1,
  "search_mode": "hybrid"
}
```

### Execution contract

Tool execution through `axiolex_execute_tool()` or `POST /execute` requires only the stable `tool_id` returned during discovery and arguments matching the tool schema.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `tool_id` | string | Yes | Stable Axiolex identifier returned during discovery |
| `arguments` | object | Yes | Arguments validated against the current tool schema |
| `idempotency_key` | string | No | Optional client key for request de-duplication |
| `timeout_ms` | integer | No | Execution timeout override, subject to the server limit |

```json
{
  "status": "success",
  "tool_id": "aina_markets:get_stock_quote",
  "execution_id": "55a735b2bfea4d7593890511d5162297",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "AAPL: $224.23 (+1.2%)"
      }
    ]
  },
  "error": null
}
```

### Standardized execution errors

Axiolex normalizes execution failures across supported transports.

| Error code | Description | Retryable |
| --- | --- | --- |
| `TOOL_NOT_FOUND` | `tool_id` does not resolve in the current catalog | No |
| `TOOL_UNAVAILABLE` | Tool transport is disabled or unavailable | No |
| `INVALID_ARGUMENTS` | Arguments failed schema validation | No |
| `UPSTREAM_TIMEOUT` | Downstream provider exceeded the execution timeout | Yes |
| `UPSTREAM_ERROR` | Downstream provider returned a runtime error | Depends |
| `RATE_LIMITED` | Axiolex or downstream provider rate limit reached | Yes |
| `INTERNAL_ERROR` | Server-side execution failure | Yes |

### Observability and artifact metadata

Discovery and execution activity can be logged for routing diagnostics, security review, and relevance evaluation.

Captured metadata includes:

* query and namespace scope
* ranked Top-K candidates and relevance scores
* execution latency
* caller identifiers
* tool and provider identifiers

Tools that produce visual or structured artifacts can also return artifact-aware metadata so host applications can route rendered output to the UI while keeping compact semantic results in the LLM context.


## Install & Quick Start

Axiolex runs as a shared FastAPI service backed by Redis for catalog state.

### 1. Install locally

```bash
git clone https://github.com/vrraj/axiolex.git
cd axiolex

make install
make start
```

This installs Axiolex with BM25 lexical retrieval and starts Redis and the Axiolex services.

For optional ColBERT semantic retrieval:

```bash
make colbert

# Then enable hybrid retrieval in .env:
AXIOLEX_HYBRID_ENABLED=true
```

The dashboard is available at:

```text
http://localhost:9700/
```

### 1a. Sign in to the dashboard first (static authentication)

When `AXIOLEX_AUTH_MODE=static`, open the login page before using any dashboard
tabs or management endpoints:

```text
http://localhost:9700/login
```

Enter the **raw value** of `AXIOLEX_API_BEARER_TOKEN` from `.env` (the text
after `=`). Do not include the `Bearer ` prefix: that prefix is only for API
and MCP `Authorization` headers. A successful sign-in creates a browser
session cookie, which the dashboard uses to load providers, tools, settings,
and other protected data. Use `http`, unless you have explicitly configured
TLS for Axiolex.

#### Inbound access modes

The default server bind is `127.0.0.1`: only the machine running Axiolex can
connect, and local development can use `AXIOLEX_AUTH_MODE=off`. An entry in
`/etc/hosts` on another machine only resolves a name; it does **not** make a
loopback-bound Axiolex server reachable.

For an authenticated LAN demonstration, bind to a network interface and use
shared-token mode:

```dotenv
AXIOLEX_HOST=0.0.0.0
AXIOLEX_AUTH_MODE=static
# Provide a strong value only through a local environment or secret manager.
AXIOLEX_API_BEARER_TOKEN=<32-byte-base64url-secret>
```

Generate the token once with a cryptographically secure random value, then keep
it in a secret manager or deployment environment (never commit it):

```bash
export AXIOLEX_API_BEARER_TOKEN="$(openssl rand -base64 32 | tr '+/' '-_' | tr -d '=')"
```

Authorized API and MCP clients send `Authorization: Bearer <token>`. Browser
operators visit `/login`, enter the token once, and receive an opaque HttpOnly
session cookie; the browser does not store the shared token. Share the token
only through an approved secret manager or other secure channel. Plain HTTP on a LAN proves
the authentication boundary but does not encrypt traffic or the token; use
direct TLS with an existing trusted certificate, or an existing enterprise
gateway, for any real deployment. Reverse proxies, public DNS, and custom CAs
are optional deployment choices—not requirements for a local Axiolex clone.

Browser-session controls are deployment settings, with the following defaults:

```dotenv
AXIOLEX_OPERATOR_SESSION_TTL_SECONDS=3600
AXIOLEX_OPERATOR_LOGIN_MAX_ATTEMPTS=5
AXIOLEX_OPERATOR_LOGIN_WINDOW_SECONDS=60
```

All values must be positive integers. Sessions use an absolute lifetime and
are invalidated when Axiolex restarts; restart Axiolex after changing any of
these settings.

### 2. Run with Docker

```bash
make docker-up
```

Verify the service:

```bash
curl http://localhost:9700/status
```

ColBERT model cache can be bind-mounted through `AXIOLEX_COLBERT_CACHE_HOST_DIR` so model downloads persist across container rebuilds.

### 3. Connect an AI client

Axiolex exposes MCP at:

```text
http://localhost:9700/mcp
```

Claude Desktop, Cursor, Codex, and other MCP-compatible clients can connect directly through Streamable HTTP or through the `@axiolex/mcp-gateway` stdio proxy.

See [Integration Surfaces & Client Access](#integration-surfaces--client-access) for configuration examples.

### 4. Use the Python SDK

```python
from axiolex import Axiolex

client = Axiolex("http://localhost:9700")

tools = client.discover(
    query="contract approval status",
    namespaces=["legal"],
    top_k=5,
)
```

### 5. Use the REST API

```bash
curl -X POST http://localhost:9700/discover \
  -H "Content-Type: application/json" \
  -d '{"query": "contract approval status", "namespaces": ["legal"]}'
```

### Optional installation extras

| Extra | Command | Purpose |
| --- | --- | --- |
| `server` | `pip install "axiolex[server]"` | FastAPI, Uvicorn, BM25S, Redis, MCP SDK, cryptography |
| `colbert` | `pip install "axiolex[colbert]"` | FastEmbed, ONNX Runtime, NumPy, ColBERT hybrid retrieval |
| `dev` | `pip install "axiolex[dev]"` | pytest, black, ruff |

> **ColBERT is optional.** `make install` provides a working BM25-based server. Run `make colbert` and enable `AXIOLEX_HYBRID_ENABLED=true` to add semantic retrieval.


## Web UI & Operational Control

The Axiolex Web UI (default: http://localhost:9700) provides a control plane for managing providers, maintaining the tool catalog, evaluating discovery quality, tuning retrieval, and monitoring system health.

### Provider Registration & Access

Manage **MCP providers (stdio and Streamable HTTP), A2A agents, and local tool definitions** from a single interface.

* Register, edit, enable, disable, and refresh providers.
* Configure transport, endpoints, authentication, and namespace assignments.
* Manage **Basic auth, Bearer tokens, and API keys** through AES-256-GCM encrypted secret storage.
* Create, edit, and assign namespaces to define business-domain discovery boundaries.

### Catalog Management

The catalog model is simple: **Redis is the only catalog. Tools enter it in exactly two ways — the local YAML registry (`source_files/tools_list.yaml`) or live provider discovery — and the search indexes always follow the catalog automatically.**

| Action | Does | Use when |
| --- | --- | --- |
| Retrieve Tools (per provider) | Live discovery → Redis → index rebuild | A provider was added or changed |
| Sync & Reindex (`POST /documents/reindex-bm25s`) | Re-reads `tools_list.yaml` → Redis → index rebuild | The local tool registry was edited |
| Refresh Catalog (`POST /catalog/refresh`) | All sources → Redis → index rebuild, with per-provider diff | Bulk refresh, CI/CD |

After any of these actions, the retrieval indexes are rebuilt eagerly — there is no first-search latency spike after a catalog change. Axiolex no longer supports adding or deleting individual tools through the UI or REST API: tools are defined by the local registry or by their providers, so the catalog is always consistent and survives restarts.

#### Catalog Refresh

Axiolex re-discovers MCP provider tools and atomically replaces the Redis catalog when you call `POST /catalog/refresh`.  The response includes a per-provider diff so operators can see which providers gained or lost tools.

```bash
curl -X POST http://localhost:9700/catalog/refresh
```

A background task also re-discovers on a configurable interval (default: 6 hours) as a safety net.  For immediate updates after a provider deploy, call the endpoint from your CI/CD pipeline.

```bash
# .env
AXIOLEX_CATALOG_REFRESH_INTERVAL_SECONDS=21600   # 6 hours (default), 0 to disable
```

### Tool Discovery & Testing

Test how Axiolex resolves real user and application requests before exposing changes to AI clients and agents.

* Run natural-language discovery queries across single, multiple, or full-catalog scopes.
* Adjust namespace scope, `top_k`, and hybrid-search behavior.
* Inspect ranked tools, relevance scores, schemas, and provider metadata.

### Retrieval Evaluation & Tuning

Evaluate retrieval quality and tune ranking behavior across the catalog.

* Compare **BM25S lexical retrieval** with **ColBERT semantic retrieval**.
* Adjust temperature, softmax cutoff, and `top_k`.
* Inspect rank and relevance-score behavior across namespaces and query types.

### System Status

Monitor operational state from the same interface.

* Service health
* Document count
* Retriever status
* Hybrid search status

The Web UI operates against the same Axiolex REST API and catalog used by the Python SDK and MCP interface.

## Security Overview

Axiolex separates security into two boundaries: **access to Axiolex** and
**Axiolex access to downstream providers**. In the current implementation,
static access to Axiolex is protected by one configured bearer token. Provider
API keys and other provider secrets remain on the Axiolex server and can be
stored in its encrypted secret store.

```text
┌─────────────────┐    Bearer token (static mode) ┌─────────────────┐   Encrypted service secrets  ┌──────────────────┐
│ Client / Agent  │ ─────────────────────────────► │ Axiolex Gateway │ ───────────────────────────► │ Provider / Tool  │
│ Claude / Codex  │   Authorization: Bearer …     │                 │   API keys, tokens, basic    │ Jira / Tavily ... │
└─────────────────┘                               └─────────────────┘                           └──────────────────┘
```

### Client Access

Axiolex supports three inbound client-access modes. `off` is for loopback-only
development. `static` is the current built-in authentication mechanism:
Axiolex validates the configured `AXIOLEX_API_BEARER_TOKEN` against the
client's `Authorization: Bearer <token>` header. It is a shared token, not
per-user identity or authorization. `external` is for deployments where a
trusted reverse proxy, API gateway, or service mesh authenticates clients and
blocks direct access to Axiolex; that external boundary may use OAuth/OIDC,
mTLS, or another enterprise mechanism.

Consuming applications and AI clients never receive downstream provider
credentials. They need only the Axiolex endpoint and, in static mode, the
Axiolex bearer token.

### Downstream Provider Credentials

Axiolex resolves and injects provider credentials server-side.

* **Encrypted secret store:** provider API keys, bearer tokens, and other secrets can be stored in `source_files/mcp_secrets.enc` using **AES-256-GCM** encryption. The master key is supplied through `AXIOLEX_SECRET_MASTER_KEY`.
* **Credential resolution:** Axiolex checks configured environment variables first and otherwise reads the encrypted secret store.
* **Runtime injection:** provider credentials are injected only when needed for execution, including into stdio provider processes through environment variables where applicable.
* **Redaction:** credentials are stripped from logs, REST payloads, and Redis metadata.

### Provider Authentication

The following authentication methods are currently supported and applied based on provider transport:

| Auth Type | MCP HTTP | MCP stdio | A2A |
| --- | --- | --- | --- |
| **API Key** | Appends to URL query | Passed as env var | Appends to URL query |
| **Bearer Token** | `Authorization: Bearer` header | Passed as env var | `Authorization: Bearer` header |
| **Basic Auth** | — | Username + token as env vars | — |
| **None** | Supported | Supported | Supported |

*— indicates an unsupported authentication method.*

The auth adapter layer is extensible — additional methods such as OAuth client credentials or AWS Signature v4 can be added without changing the discovery or execution contracts.

### Identity & Credential Model

| Dimension | Current Implementation | Extension Options |
| --- | --- | --- |
| Provider credentials | Centralized service account per provider | Per-user credential mapping or delegated OAuth |
| Client configuration | Axiolex endpoint plus shared token when static mode is enabled | Policy-specific client identity |
| User authentication | Shared token or enterprise boundary | Individual identity and authorization |
| Downstream audit identity | Shared service account | Individual user identity |

The current model supports centrally governed enterprise service accounts. Per-user delegated identity and token exchange are extension options.

For provider authentication configuration and secret-store details, see the [Technical Architecture](docs/technical_architecture.md).

## API Reference

Interactive OpenAPI / Swagger documentation is available from a running Axiolex instance at:

```text
http://localhost:9700/docs
```

### Core API & SDK Mapping

| Operation | REST endpoint | Python SDK | Purpose |
| --- | --- | --- | --- |
| Discovery | `POST /discover` | `client.discover()` | Search and rank relevant tools using BM25S / ColBERT |
| Execution | `POST /execute` | `client.execute()` | Execute a discovered tool using its `tool_id` |
| Namespaces | `GET /namespaces` | `client.list_namespaces()` | List available business-domain discovery scopes |
| System status | `GET /status` | `client.health()` | Check service health, uptime, and Redis status |

### Management & Administration

| Method | Path | Purpose |
| --- | --- | --- |
| `GET/POST/PUT/DELETE` | `/mcp-providers` | Manage MCP providers, A2A agents, and provider definitions |
| `POST/GET/DELETE` | `/mcp-providers/{id}/secret` | Store, inspect availability of, or remove encrypted provider credentials |
| `POST/PUT/DELETE` | `/namespaces/{id}` | Create and manage namespace scopes |

For complete request/response schemas, configuration options, and CLI commands, see the [API Reference](docs/api-reference.md).

## Development

For local installation and runtime setup, see [Install & Quick Start](#install--quick-start).

### MCP Tool Descriptions

Axiolex exposes three MCP tools to AI clients:

| Tool | Purpose |
| --- | --- |
| `list_namespaces` | List enabled tool domains and namespace descriptions |
| `axiolex_discover_tools` | Discover tools relevant to a natural-language request |
| `axiolex_execute_tool` | Execute a discovered tool using its `tool_id` and arguments |

Tool descriptions are defined in `axiolex/mcp/server.py` as:

* **Contract** (`_*_CONTRACT`) — defines what the tool does and should remain stable.
* **Behavior** (`_*_BEHAVIOR`) — controls guidance presented to the AI client and can be customized.

The final MCP description combines both:

```text
description = CONTRACT + " " + BEHAVIOR
```

After changing behavior text, restart Axiolex:

```bash
make stop && make start
```

### MCP Gateway Development

The stdio proxy is published as [`@axiolex/mcp-gateway`](https://www.npmjs.com/package/@axiolex/mcp-gateway). Its version is managed independently from the Axiolex Python package.

```bash
cd mcp-gateway
npm install
node index.js --endpoint http://localhost:9700/mcp
```

To publish a new gateway version:

```bash
npm publish --access public
```

### Common Makefile Targets

| Target | Purpose |
| --- | --- |
| `make install` | Install Axiolex with BM25 lexical retrieval |
| `make colbert` | Add optional ColBERT retrieval dependencies |
| `make start` | Start Redis, refresh the catalog, and run Axiolex |
| `make stop` | Stop local services |
| `make docker-up` | Run Axiolex and Redis in Docker |
| `make docker-down` | Stop Docker services |
| `make index-refresh` | Rebuild the catalog and retrieval indexes |
| `make test` | Run the test suite |
| `make format` | Format code and run lint fixes |
| `make type-check` | Run static type checks |
| `make build` | Build Python package artifacts |
| `make clean` | Remove build and Python cache artifacts |

### Docker Development Commands

```bash
make docker-logs
make docker-restart
make docker-build
make docker-down-volumes
```

For full Docker configuration, Redis deployment options, environment variables, and internal architecture, see the [Technical Architecture](docs/technical_architecture.md).

## Documentation & License

### Packages

* [GitHub Repository](https://github.com/vrraj/axiolex)
* [PyPI Package](https://pypi.org/project/axiolex/)
* [npm: @axiolex/mcp-gateway](https://www.npmjs.com/package/@axiolex/mcp-gateway)

### Documentation

* [Setup & Usage Guide](docs/setup-usage.md)
* [API Reference](docs/api-reference.md)
* [Techncan you check if tical Architecture](docs/technical_architecture.md)
* [Providers Guide](docs/mcp_providers.md)
* [Search & Retrieval Guide](docs/search-help.md)
* [MCP Client Setup](docs/mcp-clients.md) — [Claude](docs/claude-axiolex.md) · [Cursor](docs/cursor-axiolex.md) · [Codex](docs/codex-axiolex.md)

### Articles & Listings


* [Medium: Centralized Tool Discovery and Execution for AI Systems — with Axiolex](https://medium.com/@vr.rajkumar99/centralized-tool-discovery-and-execution-for-ai-systems-with-axiolex-fe7401a39247)
* [Medium: Context Engineering for Tool-Heavy Agents](https://medium.com/@vr.rajkumar99/context-engineering-for-tool-heavy-agents-lexical-routing-c1b0ebad7495)
* [Axiolex on MCP Marketplace](https://mcpmarket.com/server/axiolex)

### Third-Party Model Notice

Optional hybrid retrieval uses the pinned [`colbert-ir/colbertv2.0`](https://huggingface.co/colbert-ir/colbertv2.0) checkpoint through FastEmbed.

The model is not included in the Axiolex repository or package. Its model card declares the [MIT License](https://opensource.org/license/mit); see the [upstream model card](https://huggingface.co/colbert-ir/colbertv2.0) for current metadata and licensing details.

### License

Axiolex is available under the [GNU GPLv3](LICENSE).

You may clone, explore, modify, and build with Axiolex under the terms of GPLv3.

Commercial licensing is also available for organizations interested in incorporating Axiolex into proprietary products or custom solutions.

Contact: `ai-musings99@gmail.com`
