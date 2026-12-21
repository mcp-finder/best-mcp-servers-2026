# Best MCP Servers 2026 — Ranked Comparison of Model Context Protocol Servers

A category-by-category ranking of the **best MCP servers in 2026**, with reliability scores, maintenance status, and side-by-side comparisons. Updated quarterly.

> Full server registry with live reliability data and install snippets: [MCPfinder.org](https://mcpfinder.org)

**Last updated:** 2026-05-11 · **Servers tracked:** 500+ · **Scoring methodology:** [see below](#methodology)

---

## Why this list exists

Picking an MCP server isn't like picking an npm package. Stars don't mean what you think they mean (lots of MCPs were starred during the protocol's launch hype but never updated since). What actually matters:

- Is it **still maintained**?
- Does it have a **clear tool surface** (or does it pile everything into one mega-tool)?
- Is it **safe to point at production data**?
- Will it **break on the next SDK release**?

This list answers those questions for the categories developers ask about most.

---

## Table of contents

- [Top picks at a glance](#top-picks-at-a-glance)
- [Best MCP server for databases](#best-mcp-server-for-databases)
- [Best MCP server for web search](#best-mcp-server-for-web-search)
- [Best MCP server for file system access](#best-mcp-server-for-file-system-access)
- [Best MCP server for GitHub](#best-mcp-server-for-github)
- [Best MCP server for Slack](#best-mcp-server-for-slack)
- [Best MCP server for memory and knowledge](#best-mcp-server-for-memory-and-knowledge)
- [Best MCP server for browser automation](#best-mcp-server-for-browser-automation)
- [Best MCP server for cloud and DevOps](#best-mcp-server-for-cloud-and-devops)
- [Best MCP server for productivity (Notion, Obsidian)](#best-mcp-server-for-productivity-notion-obsidian)
- [Best MCP server for AI/LLM ops](#best-mcp-server-for-ai--llm-ops)
- [Methodology](#methodology)
- [How this list is maintained](#how-this-list-is-maintained)

---

## Top picks at a glance

| Category | Winner | Runner-up | Why |
|----------|--------|-----------|-----|
| Database | **Postgres (official)** | Supabase | Read-only by default, schema introspection |
| Web search | **Brave Search (official)** | Tavily | Free tier, no card needed, deterministic |
| File system | **Filesystem (official)** | — | The only one that nails path scoping |
| GitHub | **GitHub (official)** | — | Closest-to-complete API surface |
| Slack | **Slack (official)** | — | Stable for 12+ months |
| Memory | **Memory (official)** | Mem0 MCP | Graph model + local-first |
| Browser | **Playwright MCP (Microsoft)** | Puppeteer (official) | Multi-browser, better selectors |
| Cloud / DevOps | **AWS MCP** | Cloudflare MCP | Coverage of the major surfaces |
| Notes | **Notion MCP (official)** | Obsidian MCP | First-party maintained |
| AI / LLM ops | **OpenRouter MCP** | — | Multi-model gateway in one server |

Full per-category breakdowns below. For up-to-the-day status, the **[MCPfinder dashboard](https://mcpfinder.org)** tracks last-commit, open-issue ratio, and weekly install counts for every server here.

---

## Best MCP server for databases

### Winner: Postgres (official)

[`@modelcontextprotocol/server-postgres`](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres)

| Criterion | Score |
|-----------|-------|
| Tool surface | 9/10 — query, list_tables, describe_table |
| Read-only by default | ✅ |
| Schema introspection | ✅ |
| Maintenance | Active (Anthropic) |
| Reliability | 95/100 |

**Use when:** any Postgres workload where you want the LLM to inspect and query.
**Don't use when:** you need write access — use the database's native client + a custom MCP wrapper.

### Strong runner-up: Supabase MCP

[`supabase-mcp`](https://github.com/supabase-community/supabase-mcp)

Wider surface (tables + RPC + Auth + Storage), maintained by Supabase staff. Higher trust signal than community MCPs in this category.

### Also worth knowing

- **MySQL MCP** — `mcp-server-mysql`. Decent for simple read workloads.
- **MongoDB MCP** — `mongo-mcp`. Reasonable Mongo coverage, less polish than Postgres official.
- **ClickHouse MCP** — first-party `mcp-clickhouse`. Best for OLAP analytics.
- **BigQuery MCP** — `mcp-server-bigquery`. Good warehouse query interface.

> Detailed side-by-side at [MCPfinder's database category](https://mcpfinder.org).

---

## Best MCP server for web search

### Winner: Brave Search (official)

[`@modelcontextprotocol/server-brave-search`](https://github.com/modelcontextprotocol/servers/tree/main/src/brave-search)

| Criterion | Score |
|-----------|-------|
| Free tier | ✅ (2,000 queries/month) |
| Setup time | < 5 minutes |
| Quality | Brave's index, comparable to Google for English |
| Maintenance | Active |
| Reliability | 94/100 |

**Why it wins:** the only major search MCP with a no-card free tier and a stable official maintainer.

### Strong contenders

- **Tavily MCP** — Best for agent workflows; returns snippets pre-summarized for LLM consumption.
- **Exa MCP** — Best for "find me content like this" semantic search (vs keyword search).
- **Firecrawl MCP** — Best when you need page contents, not just snippets — crawls + cleans HTML.
- **Perplexity MCP** — Returns answers, not just links. Useful for one-shot Q&A.

---

## Best MCP server for file system access

### Winner (uncontested): Filesystem (official)

[`@modelcontextprotocol/server-filesystem`](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)

This is the only filesystem MCP with proper path scoping. Lookalike community implementations exist; this is the one to use.

**Reliability:** 98/100.

---

## Best MCP server for GitHub

### Winner: GitHub (official)

[`@modelcontextprotocol/server-github`](https://github.com/modelcontextprotocol/servers/tree/main/src/github)

| Tool coverage | ✅ Issues, PRs, repos, file contents, search |
| Auth flow | Personal access token |
| Fine-grained scopes | ✅ |
| Reliability | 96/100 |

No serious runner-up in this category — community forks add narrow features (Copilot suggestions, code review automations) but the official one is the right default.

---

## Best MCP server for Slack

### Winner: Slack (official)

[`@modelcontextprotocol/server-slack`](https://github.com/modelcontextprotocol/servers/tree/main/src/slack)

Channels, messages, threads, users, history. Stable since the protocol's launch.

**Reliability:** 91/100. The (rare) reported issues are usually Slack API rate limits, not the MCP itself.

---

## Best MCP server for memory and knowledge

### Winner: Memory (official)

[`@modelcontextprotocol/server-memory`](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)

Knowledge-graph model with `entities`, `relations`, and `observations`. Local-first — your memory file lives on disk where you can back it up and version-control it.

### Honorable mention: Mem0 MCP

Cloud-hosted with semantic search on top of stored memories. Pick this if you want cross-device memory at the cost of running your data through a hosted service.

---

## Best MCP server for browser automation

### Winner: Playwright MCP (Microsoft)

[`microsoft/playwright-mcp`](https://github.com/microsoft/playwright-mcp)

Multi-browser (Chromium, Firefox, WebKit), Microsoft-maintained, modern selector engine. Surpassed Puppeteer's official MCP in late 2025.

### Runner-up: Puppeteer (official)

[`@modelcontextprotocol/server-puppeteer`](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer)

Still solid for Chromium-only workloads. Lower setup overhead than Playwright if you don't need Firefox/WebKit.

### Hosted alternative: Browserbase MCP

For when you don't want to run a browser on the same machine as the LLM. Pricing model: per-minute.

---

## Best MCP server for cloud and DevOps

### Top: AWS MCP

[`aws-mcp`](https://github.com/RafalWilinski/aws-mcp)

CLI passthrough — every `aws` command becomes available to the LLM. Higher capability ceiling than purpose-built single-service MCPs, but requires careful scoping of the IAM role.

### Strong category contenders

- **Cloudflare MCP** — Workers, KV, R2, DNS in one. Cloudflare-maintained.
- **Kubernetes MCP** — `mcp-server-kubernetes`. Pod listing + describe + apply.
- **Terraform Cloud MCP** — Workspace operations. Useful for IaC reviews.
- **Vercel MCP** — Deployment operations.

---

## Best MCP server for productivity (Notion, Obsidian)

### Notion: official MCP

[`notion-mcp-server`](https://github.com/makenotion/notion-mcp-server)

Maintained by Notion. Pages, databases, queries.

### Obsidian: `mcp-obsidian`

Best-in-category community server. Requires the Local REST API plugin enabled in Obsidian.

---

## Best MCP server for AI / LLM ops

### Winner: OpenRouter MCP

[`openrouter-mcp`](https://github.com/heltonteixeira/openrouter-mcp)

One MCP server gives the LLM access to 200+ other models via OpenRouter. Useful for agent workflows where one model needs to delegate to another (e.g. Claude routes to Llama for code completion).

### Specialized alternatives

- **ElevenLabs MCP** — TTS generation
- **Replicate MCP** — Image / video / audio generation
- **Hugging Face MCP** — Model and dataset metadata
- **[FishMCP](https://github.com/AceDataCloud/FishMCP)** — List voice models, generate speech and retrieve a batch of audio tasks through the paid Ace Data Cloud API.

---

## Methodology

Servers are scored on five factors, each 0–20:

| Factor | What it measures |
|--------|------------------|
| **Maintenance** | Days since last commit, open-issue ratio |
| **Tool surface** | How many of the underlying API's useful endpoints are exposed |
| **Documentation** | README quality, schema docs, example configs |
| **Stability** | Reported issues vs. install count |
| **Safety** | Read-only options, scoping, secret handling |

Final score is the sum, normalized to 100. **Live numbers per server live at [MCPfinder.org](https://mcpfinder.org)** — this README is a snapshot updated quarterly.

---

## How this list is maintained

- **Quarterly refresh:** every February, May, August, November.
- **Submitting a server:** open a PR with the server, its repo URL, and notes on its tool surface. Self-submissions welcome — disclose in the PR description.
- **Removal criteria:** archived repo, 12+ months without a commit, or >50 unanswered issues open for >6 months.

Live data, daily-refreshed: [MCPfinder.org](https://mcpfinder.org).

---

## Related repos

- [Awesome MCP Servers](https://github.com/YOUR-USERNAME/awesome-mcp-servers) — exhaustive curated list
- [MCP Server Starter](https://github.com/YOUR-USERNAME/mcp-server-starter) — boilerplate for building your own
- [Claude MCP Config Examples](https://github.com/YOUR-USERNAME/claude-mcp-config-examples) — copy-paste configs
- [MCP Server Examples](https://github.com/YOUR-USERNAME/mcp-server-examples) — tutorials with working code

---

## License

CC0 — public domain. Quote any section without attribution.

---

*Maintained alongside the [MCPfinder.org registry](https://mcpfinder.org) — where this list's rankings get their data.*
