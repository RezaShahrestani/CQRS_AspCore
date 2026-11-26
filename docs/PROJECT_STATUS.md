# Project Status

> Single source of truth for any human or AI assistant continuing this project. Update at the end of every work session.

_Last updated: 2026-11-26_

## Product
**SupplierReady** (working title). An AI copilot that helps EU/Danish SMEs answer supplier questionnaires (security, GDPR, NIS2, later ESG/VSME) in the buyer's original Excel/Word file, with every answer cited to the company's own policies and previous answers.
Full rationale: [`01-product-discovery.md`](01-product-discovery.md).

## Current phase
**Phase 1: Research & validation.** Product selected; **demand NOT yet validated.**

## Decisions
| # | Decision | Reason | Date |
|---|---|---|---|
| D1 | Pursue Supplier Questionnaire Copilot (idea A) | Best mix of recurring pain, SME price gap, AI need, founder fit | 2026-11-26 |
| D2 | First segment: Danish IT services/MSP/small SaaS, 10–100 staff | Most questionnaires (NIS2 flow-down), reachable | 2026-11-26 |
| D3 | Stack: .NET 10, ASP.NET Core, Blazor Web App, PostgreSQL, Azure Container Apps (EU), Claude API via official C# SDK | Simplicity, solo speed, low cost (see discovery §7) | 2026-11-26 |
| D4 | Modular monolith; no CQRS/MediatR/microservices/vector DB in MVP | Avoid premature complexity | 2026-11-26 |
| D5 | No company registration until first paid pilot | Validate first | 2026-11-26 |

## Completed
- Market research, 3 candidates compared, recommendation (discovery doc).

## Next steps (in order)
1. Founder reviews recommendation and challenges it.
2. Write the interview script + outreach message (target: 15 interviews).
3. Collect 3 real questionnaires (anonymised) for the technical spike.
4. Week 1 milestone: repo skeleton + XLSX→draft-answers spike.

## Outstanding questions
- JYSK employment-contract side-business clause: check.
- EU inference option for Claude (data residency): verify before first pilot.
- Product name/domain availability.

## Known issues
- None (no code yet).
