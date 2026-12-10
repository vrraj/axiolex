---
description: Centralized tool discovery and execution for AI clients, enterprise applications, copilots, and agents across MCP, A2A, adapter-backed REST systems, and local/internal tools.
layout: default
title: "Axiolex: Centralized Tool Discovery & Execution"
---

# Axiolex

## Centralized Tool Discovery & Execution

Axiolex gives **AI clients, custom applications, and custom agents** a shared way to discover and execute relevant tools without configuring every downstream provider, endpoint, or credential directly.

- **AI Clients** — Claude Desktop, Cursor, Codex, and similar MCP clients connect to Axiolex for centralized tool discovery and execution.
- **Custom Applications** — HR, Legal, IT Services, Supply Chain, and other applications can scope discovery to relevant namespaces and execute matching tools.
- **Custom Agents** — agents can discover and execute MCP tools, A2A skills, adapter-backed REST capabilities, and local/internal tools through Axiolex.

> **Explore:** [GitHub](https://github.com/vrraj/axiolex) · [PyPI](https://pypi.org/project/axiolex/) · [npm gateway](https://www.npmjs.com/package/@axiolex/mcp-gateway)

---

## Axiolex in Action

Axiolex gives AI clients, applications, and agents a single gateway to discover and execute tools across MCP, A2A, REST-backed services, and internal tools — returning only the relevant few from a 72-tool catalog.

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
      <strong>MCP Prompts</strong>
      <br><sub>Reusable prompts discovered and rendered via prompts/list and prompts/get.</sub>
      <br><br>
      <a href="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-mcp-prompts.png" target="_blank"><img src="https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-mcp-prompts.png" width="100%" /></a>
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
</table>

---

## Why Axiolex?

As tool catalogs grow, loading every tool definition into every AI client becomes expensive and difficult to manage.

Anthropic documented a five-server setup with **58 tools consuming ~55K tokens before the conversation starts**, with **Jira alone accounting for ~17K tokens** in that example. [Anthropic: Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use)

The problem is broader than context size:

- **Per-client configuration** — each AI client can end up maintaining its own provider registrations and endpoints.
- **Tool selection** — larger catalogs give the LLM more competing capabilities to evaluate.
- **Credential duplication** — downstream credentials and transport details can be repeated across clients.
- **Provider changes** — new or updated providers must be made available to each consuming client.
- **Mixed transports** — MCP, A2A, adapter-backed REST systems, and local tools use different runtime patterns.

Axiolex centralizes **catalog management, discovery, ranking, execution, and downstream provider authentication** behind stable client interfaces.

### Before Axiolex

At the time of writing, **AI clients such as Claude Desktop, Cursor, and Codex, as well as custom applications and agents, typically maintain their own connections and configuration for the capabilities they use.** AI clients may also maintain their own discovered MCP tool inventory.

```text
AI Clients
Claude Desktop / Cursor / Codex
        ├──► MCP Server A
        ├──► MCP Server B
        └──► MCP Server C

Custom Applications
HR / Legal / IT Services
        ├──► MCP Server A
        ├──► REST Integration
        └──► Internal Tool

Custom Agents
        ├──► MCP Server B
        ├──► A2A Agent
        └──► Internal Tool
```

Adding or changing a provider for one consumer does not automatically propagate that capability to the others.

### With Axiolex

```text
AI Clients ───────────────┐
Custom Applications ──────┼──► Axiolex
Custom Agents ────────────┘      │
                                  ├──► MCP Servers
                                  ├──► A2A Agents
                                  ├──► REST APIs via adapters
                                  └──► Local / Internal Tools
```

AI clients, custom applications, and custom agents connect to Axiolex through stable interfaces and discover only the capabilities relevant to the current request.

---

## How Axiolex Fits

| Client side | Axiolex | Provider side |
|---|---|---|
| **AI Clients** — Claude Desktop, Cursor, Codex, similar MCP clients | **Unified Catalog** | **MCP Servers** — Streamable HTTP / stdio |
| **Custom Applications** — HR, Legal, IT Services, other internal apps | **Hybrid Discovery** — BM25S + optional ColBERT | **A2A Agents** — Agent Cards + skills |
| **Custom Agents** | **Normalized Execution** | **REST APIs** — adapter-backed |
| **MCP Streamable HTTP • REST API • Python SDK • `npx @axiolex/mcp-gateway`** | **Provider authentication handled server-side** | **Local / Internal Tools** — `tools_list.yaml` |

Custom applications can constrain discovery to relevant namespaces, while custom agents can discover A2A skills alongside other cataloged capabilities.

> **REST is native on the Axiolex client side. Provider-side REST-only systems participate through adapters**, such as the included `atlassian_rest_to_mcp` Jira reference adapter.

---

## Who Axiolex Is For

- **AI Client Power Users** — connect Claude Desktop, Cursor, Codex, and similar MCP clients to one discovery and execution gateway.
- **Custom Application Developers** — build HR, Legal, IT Services, Supply Chain, and other applications that discover tools within a controlled business scope.
- **Custom Agent Developers** — let agents discover and execute MCP tools, A2A skills, adapter-backed REST capabilities, and local/internal tools.
- **Enterprise AI & Platform Teams** — centralize provider registration, catalog lifecycle, retrieval evaluation, credentials, execution, and auditability.

---

## Enterprise Use Cases

Axiolex uses **namespaces** to define which business-domain tools are eligible for discovery before ranking them by query intent.

| User request | Search scope |
|---|---|
| "Show which business units have the largest variance between forecast and actual revenue." | Finance |
| "Check whether the Acme Inc NDA covers product evaluation." | Legal |
| "What health insurance options are available for dependents?" | HR Employee Services |
| "Find production DDR5 components with at least 24 Gb density that support 55°C, then rank them by predicted four-week supply risk." | Supply Chain |
| "Which deals expected to close this quarter are still waiting for contract approval?" | Sales + Legal |
| "Search Jira for open tickets in the SCRUM project and create a new task." | Project Management |

AI clients, custom applications, and custom agents can use **single-scope discovery**, **multi-scope discovery**, or **full-catalog discovery**.

---

## Architecture

Axiolex provides a centralized **Tool Discovery & Execution Gateway** between AI clients, custom applications, custom agents, and the providers or tools they need.

![Axiolex Architecture](https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-architecture.png)

The architecture centers on four capabilities:

- **Unified Catalog** — MCP tools, A2A skills, adapter-backed REST APIs, and local/internal tools.
- **Hybrid Discovery** — BM25S lexical retrieval with optional ColBERT semantic retrieval and namespace-based scoping.
- **Normalized Execution** — a single `execute(tool_id, arguments)` contract across MCP, A2A, REST-adapter, and internal tool providers.
- **Centralized Authentication & Security** — provider authentication handled server-side, encrypted secret storage, and audit logging.

The provider side supports **MCP Streamable HTTP and stdio, A2A skills, adapter-backed REST systems, and local/internal tools registered through `tools_list.yaml`**.

---

## Discovery & Execution

### Discovery Flow

Axiolex first limits the eligible catalog by namespace scope, then ranks the remaining tools by query relevance.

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

### Single-Scope Discovery

```python
results = client.discover(
    query="contract approval status",
    namespaces=["legal"],
    top_k=7,
)
```

### Multi-Scope Discovery

```python
results = client.discover(
    query="deals waiting for contract approval",
    namespaces=["sales", "legal"],
    top_k=7,
)
```

### Full-Catalog Discovery

A caller can omit the namespace filter to search the complete Axiolex catalog.

```python
results = client.discover(
    query="analyze supplier lead-time risk for MICRON_HBM3E in Q4 2026",
    top_k=7,
)
```

### Compound Requests

For prompts containing distinct tasks, the calling LLM, application, or agent can decompose the request before discovery.

```text
"Show open HR roles and summarize Q3 revenue variance"
       ├──► discover("open engineering roles", namespaces=["hr.recruiting"])
       └──► discover("Q3 revenue variance", namespaces=["finance"])
```

### Query Expansion

The calling LLM, application, or agent can translate conversational language into more retrieval-specific intent before discovery.

```text
"How is Apple doing lately?"
       ↓
"Apple AAPL recent stock price performance and market data"
       ↓
axiolex_discover_tools(...)
```

**Axiolex does not rewrite, expand, decompose, or orchestrate the request itself.** It ranks the query and namespace scope it receives. Execution sequencing remains with the caller, including workflows such as `discover → execute → discover`.

### One Execution Contract

Axiolex executes discovered tools through one stable contract:

```text
execute(tool_id, arguments)
```

Axiolex resolves the provider, transport, endpoint, authentication, schema validation, and response normalization server-side.

Supported execution paths include:

- **MCP Streamable HTTP**
- **MCP stdio**
- **A2A**
- **REST-only enterprise systems through adapters**
- **Local / internal tools registered with Axiolex**

### Jira REST-to-MCP Reference Adapter

The included `atlassian_rest_to_mcp` Jira adapter shows how a REST-only enterprise system can participate in the same Axiolex catalog, discovery, and execution model.

```text
Axiolex
   │
   │ MCP over stdio
   ▼
atlassian_rest_to_mcp.py
   │
   │ HTTPS REST API
   ▼
Atlassian Jira
```

---

## For Developers

Axiolex is a modular Python service with a shared catalog, retrieval layer, execution gateway, and thin client interfaces.

| Layer | Technology | Role |
|---|---|---|
| Language | **Python** | Core service, provider management, retrieval, execution |
| API / Service | **FastAPI** | REST APIs, MCP endpoint, provider management, Web UI |
| Catalog | **Redis** | Shared capability catalog and runtime metadata |
| Lexical retrieval | **BM25S** | Tool discovery and ranking |
| Semantic retrieval | **ColBERT** | Optional hybrid semantic retrieval |
| Agent access | **MCP** | Namespace discovery, tool discovery, execution |
| Application access | **Python SDK + REST API** | Programmatic application integration |
| Provider transports | **MCP Streamable HTTP + stdio + A2A** | Downstream MCP providers and A2A skills |
| REST interoperability | **Adapter-based** | Integrate REST-only enterprise systems such as Jira |
| Local tools | **`tools_list.yaml`** | Register local/internal executable tools directly with Axiolex |

### Runtime Interfaces

- **MCP** — `list_namespaces`, `axiolex_discover_tools`, `axiolex_execute_tool`, `prompts/list`, `prompts/get`
- **REST / OpenAPI** — discovery, execution, provider management, catalog operations
- **Python SDK** — thin HTTP client over the Axiolex service
- **`@axiolex/mcp-gateway`** — stdio proxy for MCP clients that cannot connect directly over Streamable HTTP
- **Web UI** — provider management, discovery testing, retrieval tuning, catalog operations, and system status

### MCP Prompts

Axiolex exposes reusable conversation prompts through the MCP `prompts/list` and `prompts/get` operations. Prompts are defined in a local YAML catalog (`source_files/prompts_list.yaml`) and rendered server-side with literal `{{argument}}` substitution.

Available prompts:

| Prompt | Description | Arguments |
|---|---|---|
| `axiolex_health` | Checks Axiolex service health via `/status` | none |
| `list_namespaces` | Lists all enabled namespaces grouped by domain | none |
| `supply_chain_tools` | Discovers tools in the `supplychain.logistics` namespace | `query` (optional) |
| `discover_tools` | Discovers tools for a query with optional namespace filter | `query` (required), `namespace` (optional) |

The gateway (`@axiolex/mcp-gateway@0.2.0+`) proxies `prompts/list` and `prompts/get` and advertises the `prompts` capability to stdio clients.

---

## Runtime Health for Tool Discovery

Axiolex keeps AI tool discovery aligned with runtime execution health, so MCP tools and A2A skills reflect what can actually execute.

- **MCP / A2A reachability**: tracks whether servers, agents, and connected services are available.
- **Tool / skill execution health**: execution failures immediately update affected tool or skill status.
- **Discovery awareness**: AI clients receive current status and can avoid unhealthy execution paths.
- **Operational status view**: shows service health, indexed tools/skills, and runtime status in one place.

Goal: keep tool and skill discovery synchronized with runtime health.

![Axiolex provider availability and status](https://raw.githubusercontent.com/vrraj/axiolex/main/images/axiolex-mcp-a2a-rest-provider-availability.png)

---

## Security & Management

Axiolex separates **client access to the Axiolex service** from **Axiolex access to downstream providers**.

### Provider Credentials

Axiolex keeps downstream provider credentials server-side.

- **Encrypted secret store** — `source_files/mcp_secrets.enc` using AES-256-GCM
- **Master key** — supplied through `AXIOLEX_SECRET_MASTER_KEY`
- **Credential resolution** — configured environment variable first, encrypted-store fallback
- **Runtime use** — credentials supplied only when needed for provider execution
- **Redaction** — secrets excluded from logs, REST payloads, and Redis catalog metadata

### Provider Authentication

| Auth Type | MCP HTTP | MCP stdio | A2A |
|---|---:|---:|---:|
| **API Key** | URL query | Environment variable | URL query |
| **Bearer Token** | `Authorization: Bearer` | Environment variable | `Authorization: Bearer` |
| **Basic Auth** | — | Username + token via environment | — |
| **None** | Supported | Supported | Supported |

*— indicates an unsupported authentication method.*

The provider-auth layer can add new authentication methods without changing Axiolex discovery or execution contracts.

### Client Access Boundary

Inbound client access is controlled by `AXIOLEX_AUTH_MODE`:

| `AXIOLEX_AUTH_MODE` | Where the server may bind | Client access | Intended use |
|---|---|---|---|
| `off` (default) | Loopback only — enforced at startup | No client authentication | Local development |
| `static` | Any interface | One shared bearer token (`AXIOLEX_API_BEARER_TOKEN`) | LAN demos, service-to-service |
| `external` | Behind a declared trusted gateway | Delegated to an identity-aware reverse proxy or API gateway (OAuth/OIDC, mTLS, API keys) | Enterprise deployment |

The server **fails closed at startup**: `off` with a non-loopback bind,
`static` with a missing or weak token, or `external` without a declared
`AXIOLEX_EXTERNAL_AUTH_GATEWAY`, refuses to start — exposing Axiolex on
a network requires `static` or `external`.

In `static` mode, browser operators sign in once at `/login` with the shared
token (HttpOnly session cookie plus a CSRF token for state-changing
requests); REST, MCP, and SDK clients send `Authorization: Bearer <token>`
directly. Sessions are held in memory with a configurable lifetime and are
cleared on restart; failed sign-ins are rate-limited per client.

For enterprise deployments, prefer `external` mode with a gateway that
authenticates users with the organization's identity provider and is the only
network path to Axiolex. See
[SECURITY.md](https://github.com/vrraj/axiolex/blob/main/SECURITY.md) for the
full inbound-security model.

### Identity Model

| Dimension | Current Implementation | Extension Options |
|---|---|---|
| Provider credentials | Centralized service account per provider | Per-user credential mapping or delegated OAuth |
| Client configuration | Axiolex server connection only | Axiolex server connection only |
| User authentication | Shared bearer token (`static`) or enterprise gateway (`external`) | Per-user identity or delegated OAuth |
| Downstream audit identity | Shared service account | Individual user identity |

### Management & Control Plane

The Axiolex Web UI provides:

- provider configuration;
- discovery testing;
- retrieval tuning;
- catalog sync & reindex and `POST /catalog/refresh` for CI/CD-triggered re-discovery;
- system status;
- encrypted provider secret management;
- Redis-backed catalog state.

---

## Enterprise Hardening & Extensions

Axiolex combines a fail-closed startup security model with a modular architecture that accommodates organization-specific security, governance, and operational requirements. Depending on the deployment environment, organizations may consider:

- **Gateway & Network Security** — Integration with existing API gateways, reverse proxies, SSO/OIDC, and network security policies using `external` authentication mode.
- **State & Runtime Protection** — Alignment with organizational standards for Redis access, service isolation, and credential management.
- **Policy-Based Authorization** — Extension of namespace-based scoping to support role-based access and organizational governance policies.
- **Delegated Identity** — Extension of provider authentication to accommodate per-user credentials and delegated OAuth.
- **Audit & Observability** — Integration with enterprise logging, monitoring, and audit infrastructure.

These considerations are deployment-specific and can be addressed through existing infrastructure or extensions to Axiolex's modular architecture.

---

## Deployment & Interfaces

Axiolex runs as a shared **FastAPI service** with **Redis-backed catalog state** and exposes the same discovery and execution backend through MCP, REST, and the Python SDK.

```text
Python SDK ─┐
REST API   ─┼──► Axiolex FastAPI Service ───► Redis Catalog State
MCP        ─┘                │
                             ├──► MCP Servers
                             ├──► A2A Agents
                             ├──► REST APIs via adapters
                             └──► Local / Internal Tools
```

### Client Interfaces

#### MCP Streamable HTTP

```text
http://localhost:9700/mcp
```

#### MCP stdio proxy

For MCP clients that require stdio:

```bash
npx -y @axiolex/mcp-gateway --endpoint http://localhost:9700/mcp
```

#### Python SDK

```bash
pip install axiolex
```

#### REST API

```text
POST /discover
POST /execute
GET  /namespaces
```

MCP prompts (`prompts/list`, `prompts/get`) are available at the `/mcp` endpoint.

All client interfaces use the same Axiolex catalog, discovery engine, and execution layer.

---

## Install & Quick Start

### Run Locally

```bash
git clone https://github.com/vrraj/axiolex.git
cd axiolex

make install
make start
```

`make start` launches Axiolex with BM25S lexical retrieval and Redis-backed catalog state.

### Optional ColBERT Retrieval

```bash
make colbert
```

Enable hybrid retrieval in `.env`:

```text
AXIOLEX_HYBRID_ENABLED=true
```

### Verify the Service

```bash
curl http://localhost:9700/status
```

The Web UI is available at:

```text
http://localhost:9700/
```

### Docker

```bash
make docker-up
```

### Python SDK Example

```python
from axiolex import Axiolex

client = Axiolex("http://localhost:9700")

tools = client.discover(
    query="contract approval status",
    namespaces=["legal"],
    top_k=5,
)
```

---

## Extensibility

Axiolex can add new providers, tools, authentication methods, and business scopes without changing the client-facing discovery and execution contracts.

- **MCP providers** — register Streamable HTTP or stdio MCP servers
- **A2A agents** — discover Agent Cards and skills
- **REST systems** — expose REST-only enterprise systems through adapters
- **Local / internal tools** — register executable tools through `tools_list.yaml`
- **MCP prompts** — define reusable conversation prompts in `prompts_list.yaml`
- **Namespaces** — add new business-domain scopes
- **Authentication** — extend provider auth handling with additional methods
- **Identity** — add delegated identity or per-user provider credentials
- **A2A workflows** — extend synchronous execution with task IDs, polling, status updates, or streaming

---

## Documentation & Links

### Packages

* [GitHub Repository](https://github.com/vrraj/axiolex)
* [PyPI Package](https://pypi.org/project/axiolex/)
* [npm: @axiolex/mcp-gateway](https://www.npmjs.com/package/@axiolex/mcp-gateway)

### Documentation

* [Setup & Usage Guide](setup-usage.md)
* [API Reference](api-reference.md)
* [Technical Architecture](technical_architecture.md)
* [Providers Guide](mcp_providers.md)
* [Search & Retrieval Guide](search-help.md)
* [MCP Client Setup](mcp-clients.md) — [Claude](claude-axiolex.md) · [Cursor](cursor-axiolex.md) · [Codex](codex-axiolex.md)

### Articles & Listings

* [Medium: Centralized Tool Discovery and Execution for AI Systems — with Axiolex](https://medium.com/@vr.rajkumar99/centralized-tool-discovery-and-execution-for-ai-systems-with-axiolex-fe7401a39247)
* [Medium: Context Engineering for Tool-Heavy Agents](https://medium.com/@vr.rajkumar99/context-engineering-for-tool-heavy-agents-lexical-routing-c1b0ebad7495)
* [Axiolex on MCP Marketplace](https://mcpmarket.com/server/axiolex)

## License

Axiolex is available under the [GNU GPLv3](../LICENSE).

Commercial licensing is also available for organizations interested in incorporating Axiolex into proprietary products or custom solutions.
