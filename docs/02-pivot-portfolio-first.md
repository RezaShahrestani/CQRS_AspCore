# Pivot: portfolio-first, low-regulation

_Date: 2026-11-26 · Supersedes the recommendation in `01-product-discovery.md` (idea A is parked, not deleted)_

## New priorities (from founder)
1. Avoid GDPR-heavy / regulation-driven domains (risky, slow for a solo dev).
2. No CQRS or other patterns unless a real need appears.
3. **Portfolio weight as an AI engineer > immediate sellability.** The project should be impressive, public and recognisable. Commercial potential is a secondary bonus.

## What makes an AI-engineering portfolio project carry weight (2026)
Synthesised from hiring-focused write-ups (directional, not hard data): [DEV](https://dev.to/klement_gunndu/5-ai-portfolio-projects-that-actually-get-you-hired-in-2026-5bpl), [Louis Bouchard](https://www.louisbouchard.ai/what-i-look-for-when-hiring-ai-engineers/), [techinterview.org](https://www.techinterview.org/post/3233475399/ai-portfolio-built-with-ai-2026-interviews/).
- **An eval suite with published numbers.** This is the strongest signal. It shows decisions made with data.
- **Agents that use tools, recover from failure, and have safety boundaries**, not a chat demo.
- **Real users**: downloads/stars beat a polished demo nobody runs.
- **Documented trade-offs**: README, LESSONS.md, blog posts.
- Depth over breadth: one deep project > five clones.

"Big name" value comes from riding an ecosystem with many professionals (talks, blogs, community), not from the domain alone.

## Revised candidates

| | **1. Verified SQL Server tuning agent** | 2. .NET LLM eval/regression harness | 3. Delivery-risk agent (Jira/Azure DevOps) |
|---|---|---|---|
| Idea | Agent diagnoses slow queries (Query Store, plans, DMVs), proposes fixes, **tests them on a non-prod DB and measures the gain** | xUnit-style evals + CI for prompts/agents in .NET | Reads backlog + git, flags cross-team dependency/release risk |
| Showcases | Agent loop, tool use, MCP, sandboxed verification, safety guardrails, **public benchmark** | Evals deeply, but no agent/product story | Agents + integrations |
| Uses your strengths | SQL Server + .NET + architecture: **very strong** | .NET | Delivery-lead domain |
| Competition | Redgate Monitor (~$1.2k/server/yr, seen as "behind on AI"), SolarWinds DPA AI assistant, community MCP servers that only *expose* data | Microsoft.Extensions.AI.Evaluation (first party) | Atlassian Rovo, GitHub Copilot, Microsoft |
| Regulation/GDPR | Low: runs locally, reads metadata/plans, no hosted customer data | None | Medium (employee/work data) |
| Recognition path | SQL Server community (SQLBits, PASS Data Community Summit, blogs), MCP ecosystem, .NET AI | Niche | Weak, since platform vendors own it |
| Later monetisation | Pro/team edition, consulting, hosted reports | Weak | Weak |
| **Verdict** | **Recommended** | Build its eval ideas *inside* #1 | Reject |

Sources: [Microsoft SQL MCP Server](https://devblogs.microsoft.com/azure-sql/introducing-sql-mcp-server) (CRUD/data access, not tuning), [mssql-performance-mcp](https://app.unpkg.com/mssql-performance-mcp@1.2.2/files/README.md), [SqlAugur](https://nuget.org/packages/sqlaugur), [Redgate vs SolarWinds pricing (G2)](https://g2.com/compare/redgate-sql-monitor-vs-solarwinds-dpa), [Redgate AI review (G2)](https://www.g2.com/products/redgate-monitor), [SolarWinds DPA AI](https://www.solarwinds.com/ko/database-performance-analyzer/use-cases/ai-database-monitoring).

## Recommendation: "Verified SQL Server tuning agent" (working name: _PlanSmith_)

**Differentiator:** existing tools *suggest* indexes. Existing MCP servers *expose* DMVs to a chat model. Nobody (that we found) closes the loop with **propose → apply on a sandbox → measure → keep only proven wins → explain**. That loop is a real agent, and it is what makes it portfolio-grade.

**Form factor (no SaaS, no hosted data):**
- `dotnet tool` CLI: `plansmith analyze --conn "<read-only conn>"` → Markdown/HTML report.
- MCP server mode, usable from Claude Code, VS Code Copilot, etc.
- Bring-your-own API key. **Zero hosting cost for us**, and no customer data on our servers.

**Safety by design (a portfolio talking point):** read-only login on target, fixes only applied to a separate sandbox DB the user designates, statement allow-list, timeouts and rate limiting, query text/literals scrubbed before sending to the LLM (optional), full audit log of tool calls.

**Public benchmark (the centrepiece):** SQL Server in Docker with a public sample DB (e.g. Stack Overflow sample DB / AdventureWorks), 15–20 seeded problems: missing index, implicit conversion, non-SARGable predicate, key lookups, parameter sniffing, scalar UDFs, bad stats. Score = % solved + measured improvement (logical reads / CPU / duration) + cost per run. Published in the README and compared across models and prompts.

### Architecture (simple)
```
PlanSmith.Cli (dotnet tool) ─┐
PlanSmith.Mcp (MCP server) ──┼─> PlanSmith.Core
                             │     ├─ Collectors  (Query Store, DMVs, plans: read-only SQL)
                             │     ├─ Agent       (Claude API tool-use loop, C# SDK)
                             │     ├─ Sandbox     (apply fix + measure on sandbox DB)
                             │     └─ Report      (Markdown/HTML)
PlanSmith.Bench ─────────────┘   (Docker SQL Server + seeded problems + scoring)
```
- .NET 10, `Microsoft.Data.SqlClient` + Dapper (no EF; we're running diagnostic SQL), official Anthropic C# SDK, official MCP C# SDK, xUnit + Testcontainers (SQL Server).
- **No CQRS, no MediatR, no web UI** for v1. Microsoft Agent Framework is optional. Start with the plain SDK tool loop so you understand every step, then evaluate MAF as an ADR later.
- Model: `claude-opus-5-5` default ($4/$20 per MTok). The benchmark will tell us whether a cheaper model holds quality.

### Cost
| Item | Cost |
|---|---|
| Hosting | €0 (local tool, GitHub for code/CI/releases, NuGet free) |
| SQL Server Developer edition in Docker | Free |
| LLM during development + benchmark runs | Est. €0.50–1.50 per analysis run (50–150k tokens across the loop). Budget **€20–40/month** |

### 4-week plan (5–8 h/week)
| Week | Milestone | Acceptance criteria |
|---|---|---|
| 1 | Repo, solution, CI. Docker SQL Server + sample DB. Collectors: top N queries from Query Store with plans + wait stats | `plansmith collect` prints top 10 expensive queries with plan summaries. Integration tests via Testcontainers pass |
| 2 | Agent loop with tools (`get_plan`, `get_indexes`, `get_stats`, `get_table_schema`), structured diagnosis output | On 5 seeded problems, the agent names the correct root cause in ≥ 3 |
| 3 | Sandbox verification: apply candidate fix on sandbox DB, re-run query, compare reads/CPU, roll back. Report generation | Report shows before/after numbers. No write ever hits the target connection (tested) |
| 4 | Benchmark harness (15+ problems, scoring, cost), MCP server mode, README with results + GIF, first blog post | `plansmith bench` reproduces published numbers. Works from Claude Code via MCP |

After v1: publish to NuGet, post to r/SQLServer, r/dotnet, LinkedIn, and submit a talk to a SQL community event. Then gather feedback from real DBAs/devs before any Pro features.

### Risks / assumptions
| Risk | Mitigation |
|---|---|
| Verification needs representative data. Gains on a tiny sandbox can mislead | Users point at a restored non-prod copy. The report states the sandbox size. The benchmark uses a realistic DB |
| Agent proposes harmful changes (e.g. index bloat) | Changes are only *recommended*. Index cost is shown (size, write overhead). Nothing applied to target |
| "Just another MCP server" perception | Lead with the benchmark and verification loop, not the MCP |
| Low monetisation | Accepted trade-off per new priorities. Pro/team edition possible if usage appears |
| Plans/query text may contain sensitive literals | Opt-in literal scrubbing. Local-only execution. Documented data flow |
