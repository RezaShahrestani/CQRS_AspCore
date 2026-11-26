# Project Status

> Single source of truth for any human or AI assistant continuing this project. Update at the end of every work session.

_Last updated: 2026-11-26_

## Product
**PlanSmith** (working name). An open-source AI agent for SQL Server performance tuning. It diagnoses slow queries, tests candidate fixes on a sandbox database, and reports only measured improvements. It ships as a `dotnet tool` CLI and an MCP server, with a public benchmark.
Rationale: [`02-pivot-portfolio-first.md`](02-pivot-portfolio-first.md). Earlier discovery (parked idea A): [`01-product-discovery.md`](01-product-discovery.md).

## Goals (priority order)
1. Portfolio weight as an AI engineer (agents, tool use, evals, safety, public results).
2. Real usage by SQL Server developers/DBAs.
3. Optional later monetisation.

## Current phase
**Phase 2: Architecture & setup** (pending founder confirmation of the pivot).

## Decisions
| # | Decision | Reason | Date |
|---|---|---|---|
| D1 | ~~Supplier Questionnaire Copilot~~ → **parked** | Founder: avoid GDPR/regulation-heavy domains | 2026-11-26 |
| D2 | Build verified SQL Server tuning agent | Strongest portfolio signal + founder's SQL Server/.NET strengths, low regulation | 2026-11-26 |
| D3 | Local CLI + MCP server, bring-your-own API key, no SaaS | Zero hosting cost, no hosted customer data | 2026-11-26 |
| D4 | .NET 10, Microsoft.Data.SqlClient + Dapper, Anthropic C# SDK, MCP C# SDK, xUnit + Testcontainers | Simple, fits diagnostic SQL workload | 2026-11-26 |
| D5 | **No CQRS/MediatR/web UI** in v1. Plain SDK tool loop before any agent framework | Avoid unneeded complexity. Learn the fundamentals | 2026-11-26 |
| D6 | Public benchmark is a v1 requirement | Evals are the key portfolio signal | 2026-11-26 |

## Completed
- Market research and first recommendation (01).
- Pivot analysis and new recommendation (02).

## Next steps
1. Founder confirms pivot and name.
2. Create a dedicated public GitHub repo (current repo name `CQRS_AspCore` no longer fits).
3. Week 1 milestone: solution skeleton, CI, Docker SQL Server + sample DB, Query Store collector.

## Open questions
- Which sample DB for the benchmark (Stack Overflow sample vs AdventureWorks)? Decide in week 1 based on size/realism.
- Licence: MIT vs Apache-2.0 (Apache-2.0 if a Pro edition may follow).

## Known issues
- None (no code yet).
