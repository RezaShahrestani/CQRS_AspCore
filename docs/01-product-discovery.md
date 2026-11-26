# Product Discovery — Phase 1

_Date: 2026-11-26 · Status: recommendation made, **demand not yet validated**_

## 1. Founder fit (what we optimise for)

| Factor | Implication |
|---|---|
| 10+ yrs C#/.NET, SQL Server, Azure, architecture | Build document-heavy B2B tooling where .NET's Office/PDF libraries are a real advantage |
| IT Delivery Lead at a large retailer (JYSK) | Understands **buyer-side** procurement, supplier onboarding and vendor risk. That's useful domain insight. Check the employment contract for side-business/conflict clauses before launch |
| 5–8 h/week | MVP must be **one workflow**, no marketplace, no data-scraping pipelines, low support load |
| Denmark/EU | EU regulation (NIS2, GDPR, CSRD/VSME, EAA) creates *recurring, mandated* paperwork. That's the opportunity space |
| Wants recurring revenue, 100 customers > moonshot | B2B SMEs paying €50–150/mo. 100 customers ≈ €7–12k MRR |

**Filter applied to every idea:** (1) recurring pain, not one-off; (2) buyers with budget; (3) AI does something ChatGPT/Copilot can't do well *out of the box* (workflow, memory, formats, evidence); (4) solo-buildable MVP in ≤ 4 weeks at 5–8 h/week; (5) reachable customers.

## 2. Ideas considered and rejected early

| Idea | Why rejected |
|---|---|
| Meeting/document summarisers, chatbots | Copilot/ChatGPT already do this adequately |
| Danish bookkeeping/receipt AI | Dinero, e-conomic, Billy dominate. The 2024 bookkeeping law favours registered systems, so entry is costly |
| Generic RFP software for mid-market | Loopio, Responsive, Arphie, AutoRFP are well funded and sell at $10k–60k/yr |
| Developer tools for .NET | Crowded, devs hate paying, and IDE vendors bundle AI for free |

## 3. Three candidate opportunities

### A. Supplier Questionnaire Copilot for EU SMEs (security, GDPR, NIS2, ESG)

**Problem.** SMEs that sell to larger companies or the public sector repeatedly get supplier questionnaires: security (CAIQ/SIG-style), GDPR/DPA, NIS2 supply-chain, ESG/CSRD. They come as messy Excel/Word/portal forms, often 100–1,000 questions, with 10–15 business days to respond. Most answers repeat earlier ones. Small firms have no compliance team, so a salesperson, IT lead or the owner loses days per questionnaire, and deals stall.

**Evidence (secondary, needs primary validation):**
- Vendors note questionnaires "can be a significant burden for suppliers, especially small businesses"; MIT research on SME TPRM describes questionnaires of 1,000+ questions ([Panorays](https://panorays.com/blog/why-vendors-hate-security-questionnaires/), [MIT CAMS](https://cams.mit.edu/wp-content/uploads/Exploring-Shortcomings-in-Third-Party-Risk-Management-of-Small-and-Medium-Sized-Enterprises-SMEs.pdf)).
- Founders report it's "a real time-sink… I've watched it stall deals" ([Indie Hackers](https://www.indiehackers.com/post/founders-selling-to-enterprise-how-are-you-handling-the-security-questionnaire-subprocessor-asks-bcff95f018)). Typical deadline 10–15 business days ([Wolfia](https://wolfia.com/blog/first-enterprise-security-questionnaire)).
- **NIS2 flow-down:** in-scope entities must impose security requirements on suppliers, and DLA Piper expects suppliers to "see an increase in questionnaires" ([RSM Denmark](https://www.rsm.global/denmark/en/service/nis-2-directive), [DLA Piper](https://www.dlapiper.com/en-at/insights/publications/2025/12/nis2-directive-explained-part-3-supply-chain-security)).
- **ESG:** the Omnibus I *value-chain cap* lets companies under 1,000 employees refuse CSRD data requests beyond the VSME standard. Requests will still come, now in a more standardised shape ([Coolset](https://www.coolset.com/academy/vsme-update-2026), [EcoVadis](https://ecovadis.com/blog/value-chain-action-reporting-after-omnibus/)).

**Customers.** EU B2B SMEs with 10–250 staff selling to enterprises or municipalities: IT service providers/MSPs, small SaaS, software consultancies, logistics, facility services, manufacturing subcontractors. Start in Denmark/Nordics. Buyer is the CEO, sales lead or IT manager.

**Competition.**

| Competitor | Price (public/3rd-party) | Gap for our segment |
|---|---|---|
| Loopio / Responsive / Arphie | Arphie est. $36k–60k+/yr ([AutoRFP blog](https://autorfp.ai/blog/arphie-pricing)) | Enterprise sales cycles, far too expensive |
| AutoRFP.ai | $899–1,299/mo, annual ([Inventive](https://www.inventive.ai/blog-posts/autorfp-pricing)) | Mid-market, annual contract |
| Conveyor, HyperComply, SecurityPal | Quote-based, typically $15k–35k/yr ([ComplyJet](https://www.complyjet.com/blog/best-security-questionnaire-automation)) | Built for SaaS sellers with trust centres |
| Vanta / Drata / Secureframe | Bundled into GRC suites ($5k+/yr) | You must buy the whole compliance platform |
| **Knowally** | Free tier; Starter **$99/mo**, 10 runs/mo ([GetApp](https://www.getapp.com/all-software/a/knowally/)) | **Closest threat.** Self-serve and cheap, but security-only and US-framework focus (CAIQ/SIG/SOC 2) |
| ComplyDog | ~$500/yr (3rd-party listings) | GDPR-tooling focus |

**Differentiation (testable hypotheses):**
1. **EU-regulation-native.** One answer library covering security + GDPR + NIS2 + VSME/ESG, in Danish and English. US tools focus on SOC 2.
2. **Works on the customer's original file.** Fill the buyer's Excel/Word in place, keeping its formatting and dropdowns. This is where .NET (OpenXML/ClosedXML) shines, and generic chat tools fail.
3. **Evidence-cited answers + gap flags.** Every answer links to the policy paragraph or prior answer it came from. Unsupported questions are flagged, never invented.
4. **SME pricing, monthly, no sales call.**

**Why AI is needed.** Question wording varies endlessly ("Do you encrypt data at rest?" vs "Describe cryptographic controls for stored PII"). Semantic matching, drafting from evidence and Danish/English translation are LLM-native. Rule-based software can't do it, and ChatGPT alone can't keep a curated, versioned answer library or write back into the original file.
**Defensibility: moderate.** The AI itself is copyable. The moat is the customer's accumulated, approved answer library (switching cost), file-format robustness, and EU/Danish focus and distribution.

**Commercials.** €49 (solo) / €99 (team) / €199 (multi-framework) per month. AI cost ≈ €1–3 per 200-question questionnaire (see §6). Gross margin > 90%. CAC challenge: SMEs don't search for "questionnaire automation" until the pain hits. Reach them through MSP/IT-partner channels, DI/Dansk Erhverv networks, LinkedIn content on NIS2 supplier requirements, and accountants/consultants who help SMEs with compliance.

**MVP complexity: medium-low.** Upload docs → extract Q&A library → upload questionnaire (xlsx/docx) → AI drafts answers with citations → human review → export filled file. Technical risks: messy Excel layouts (question/answer column detection) and hallucinated compliance claims (mitigate with citations, an "unsupported" status and mandatory review). One developer can maintain it.

### B. Tender go/no-go & requirement extraction for Danish SMEs

**Problem.** Public tenders (udbud.dk / TED) carry 50–300 pages of documents. SMEs struggle to judge fit, find mandatory requirements and build a compliance matrix, and many don't bid at all. KFST and the European Court of Auditors both point to the administrative burden on SMEs ([KFST 2013](https://www.kfst.dk/media/2860/20130527-smaa-og-mellemstore-virksomheders-deltagelse-i-udbud-analyse.pdf), [ECA 2023](https://www.eca.europa.eu/ECAPublications/SR-2023-28/SR-2023-28_DA.pdf)). EU tenders average only 3.6 bids.

**Competition (crowded in 2026):** Mercell (incl. AI Bid Buddy add-on), Tendium (entry ~€125/mo), UdbudsVagten, Tenderly (partnered with DI Bilbranchen), Tenderwolf, TendersGo ($19/mo) and many new AI entrants ([Tendium](https://checkthat.ai/brands/tendium), [Mercell](https://info.mercell.com/en/for-suppliers/ai-bid-assistance/), [DI](https://www.danskindustri.dk/medlemsforeninger/foreningssites/bilbranchen/arrangementer/webinarer/webinar-effektiviser-dine-udbudsprocesser/)).
**AI fit:** very strong (long-document extraction, Danish legal language).
**Weaknesses:** Denmark-only TAM is small, incumbents own the alert/data channel, SMEs bid irregularly (churn risk), and a crowd of AI competitors arrived in 2025–26.
**Note:** the tender *answering* step uses the same engine as A, so this is a natural **expansion** of A, not a separate product.

### C. EAA accessibility fix assistant for small webshops

**Problem.** The European Accessibility Act applies since June 2025. Webshops need WCAG 2.1 AA. Overlays are widely criticised as not achieving compliance ([Fudge](https://www.fudge.ai/blog/european-accessibility-act-shopify/)).
**Competition:** accessiBe ($59/mo), UserWay ($49/mo), AccessibilityWay ($39/mo), Accessify ($4.99/mo), plus agencies at €1.5k–10k ([Shopify App Store](https://apps.shopify.com/accesswidget), [Eye-Able](https://eye-able.com/blog/cost-eaa-compliant-website)).
**AI fit:** real (alt text, code-fix suggestions), but automated scanners (axe, Lighthouse) already find most issues for free.
**Weaknesses:** price race to $5/mo, Shopify platform dependency, legal-liability exposure ("you said I'm compliant"), and the microenterprise service exemption reduces urgency. Enforcement is patchy.

## 4. Comparison

| Criterion | A. Supplier Questionnaire Copilot | B. Tender analysis (DK) | C. EAA accessibility |
|---|---|---|---|
| Pain frequency | Recurring (per deal / yearly review) | Irregular (per tender) | One-off + monitoring |
| Pain severity | High: blocks revenue | High, but optional (can skip bidding) | Medium (fine risk, low enforcement) |
| Evidence of willingness to pay | Yes: $99–$1,299/mo tools exist, enterprise $15k+ | Yes: Tendium/Mercell subscriptions | Yes, but cheap ($5–59/mo) |
| Competition at SME price point | Low–medium (Knowally) | High and rising | Very high |
| AI genuinely needed | Yes | Yes | Partly |
| Defensibility | Medium (answer library lock-in, EU focus) | Low–medium | Low |
| MVP effort (5–8 h/wk) | ~4 weeks | ~4–5 weeks (+ data ingestion) | ~3 weeks |
| Run cost / customer / month | €1–10 AI + shared hosting | €5–20 (many long docs) | Low |
| Price potential | €49–199/mo | €50–150/mo | €10–50/mo |
| Market size reachable solo | EU-wide, English + Danish | Denmark/Nordics | EU-wide but commoditised |
| Founder fit (.NET Office docs, buyer-side insight) | **Strong** | Medium | Weak |
| **Verdict** | **Recommended** | Later expansion of A | Reject |

## 5. Recommendation: A, with a narrow wedge

**Working title:** _SupplierReady_ (placeholder, not trademark-checked).

**Wedge (first 10 customers):** Danish B2B companies with 10–100 employees, mainly IT services, MSPs and small SaaS/software firms, who receive security/GDPR/NIS2 questionnaires from enterprise or public customers. They feel the pain most and are easiest to reach. ESG/VSME comes second, once interviews confirm demand.

**Value proposition:** "Answer your next supplier questionnaire in an hour, not three days, in the buyer's own Excel file, with every answer traced to your own policies."

**Honest assessment:** demand is plausible, not proven. The secondary evidence is good (regulation, existing paid tools), but nothing yet shows Danish SMEs will pay *us* €99/mo. Knowally proves the price point exists and also shows a competitor already sits there. If validation fails (see §8), we stop or pivot before writing serious code.

## 6. MVP scope (deliberately small)

**In:**
1. Sign in (single user per company for MVP).
2. Upload knowledge sources: policies (PDF/DOCX) and previously answered questionnaires (XLSX).
3. Upload a new questionnaire (XLSX first; DOCX second). Detect question column/rows, with the user confirming the mapping.
4. AI drafts each answer with: answer text, confidence, cited source snippet, status (`Drafted` / `Needs input` / `Not supported by sources`).
5. Review grid: accept / edit / reject. Approved answers go into the answer library.
6. Export: the original XLSX with answers written into the right cells.
7. Danish + English questions and answers.

**Out (until customers ask):** trust centre, portal integrations (OneTrust, etc.), multi-user roles, SSO, Stripe billing, CRM integration, PDF form filling, ESG calculations, fine-tuning, vector DB, agents.

## 7. Proposed technology stack

| Layer | Choice | Why / trade-off |
|---|---|---|
| Runtime | **.NET 10 (LTS)**, ASP.NET Core | Mandatory. LTS until Nov 2028 |
| UI | **Blazor Web App** (server interactivity) + MudBlazor | One language, fastest path for a CRUD + review-grid app. Trade-off: less ecosystem than React. Fine for a B2B tool with < 1,000 users. Revisit only if the UI becomes the product |
| Architecture | **Modular monolith**, one deployable, vertical slices. **No CQRS/MediatR/microservices** in MVP | Fewest moving parts. Add structure when pain appears |
| Database | **PostgreSQL** (Azure Database for PostgreSQL Flexible, EU region) + EF Core | Cheap, managed. `pgvector` and full-text search are available later without another service |
| Retrieval | **No vector DB in MVP.** A per-customer answer library + policy text (typically 30–150k tokens) goes into the prompt with **prompt caching**. Add Postgres full-text/pgvector when libraries exceed ~300k tokens | Removes a whole subsystem. Caching makes repeated context cheap |
| LLM | **Claude API, official Anthropic C# SDK**. Default model `claude-opus-5-5` ($4/$20 per MTok, cache reads $0.20). Structured outputs for the answer JSON, citations enabled on documents | Best quality on evidence-grounded drafting. Measure cost/quality per route before trying a cheaper model. The AI layer sits behind one interface |
| Files | Azure Blob Storage. **ClosedXML** (xlsx), **DocumentFormat.OpenXml** (docx), **PdfPig** (pdf text) | All free/MIT. Format write-back is the differentiator |
| Background work | `BackgroundService` + a DB-backed job table | No queues/Functions until volume requires them |
| Hosting | **Azure Container Apps** (consumption), EU region | Scale-to-zero, managed TLS, containers keep you portable. You know Azure |
| Auth | ASP.NET Core Identity (email + password, magic link later) | Free, in-stack. Move to Entra External ID only if customers want SSO |
| CI/CD | GitHub Actions → container → ACA | Free tier sufficient |
| Observability | Application Insights / OpenTelemetry (free tier) + structured logs, including AI token usage per request | Cost visibility from day 1 |
| Payments (Phase 5) | Stripe (B2B EU reverse charge) or Paddle (merchant of record) | Decide after validation |
| Dev tools | VS Code or Rider + **one** coding agent (Claude Code), xUnit, Testcontainers for Postgres | Avoid paying for overlapping assistants |

### Estimated monthly running cost (MVP, < 20 customers)

| Item | €/month |
|---|---|
| Azure Container Apps (scale-to-zero, light use) | 0–10 |
| Azure PostgreSQL Flexible B1ms + 32 GB | ~15–25 |
| Blob storage, App Insights (free tier), domain | ~3 |
| Claude API | ~€2 per 200-question questionnaire (80k cached context × ~10 batched calls + ~60k output/thinking tokens on Opus 5.5). 20 customers × 3/month ≈ **€120** |
| **Total** | **~€40 fixed + ~€2 per questionnaire processed** |

AI cost is the variable part. At €99/mo a customer would need ~40 questionnaires/month before margin is threatened, so add a fair-use limit later.

**Data protection:** customers upload security policies, which is sensitive. Requirements: EU-hosted storage/DB, Anthropic DPA, no training on customer data (API default), document deletion on request, a sub-processor list, and least-privilege access. Verify available EU inference options (Anthropic `inference_geo`, or Claude via Microsoft Foundry in an EU region) before the first paying customer. Our own product will receive security questionnaires, so we will eat our own dog food.

## 8. Validation plan (before and during MVP)

**Week 0–2, in parallel with setup (no product needed):**
1. 15 problem interviews (30 min) with Danish IT/MSP/SaaS SMEs. Ask: how many questionnaires last 12 months? Hours each? Who does it? What tools? Ever lost/stalled a deal?
2. **Concierge test:** offer 3–5 of them a free fill of a real questionnaire within 48 h (done semi-manually with our prototype prompts). Measure time saved and accuracy.
3. Landing page + waitlist with a price shown (€99/mo). Post about NIS2 supplier requirements on LinkedIn.

**Kill/continue criteria (by end of week 4):**
- ≥ 8 of 15 interviewees handle ≥ 4 questionnaires/year and spend ≥ 4 h each → continue.
- ≥ 3 provide a real questionnaire for the concierge test → continue.
- ≥ 2 agree to a paid pilot (even €49) or a letter of intent → build Phase 5.
- Otherwise: re-check the ESG/VSME segment or tender angle (B) before writing more code.

**Key assumptions to validate:**
| # | Assumption | Risk if wrong |
|---|---|---|
| A1 | Danish SMEs get questionnaires often enough (≥ 4/yr) | No recurring value → churn |
| A2 | They'll upload sensitive policies to a small vendor | Trust barrier. Mitigate with an EU-hosting story and a DPA |
| A3 | Accuracy with citations is good enough that review is faster than writing | Core value fails |
| A4 | Excel write-back works on real-world files | Differentiator fails |
| A5 | They pay €49–199/mo instead of using ChatGPT + copy/paste | Price/positioning wrong |
| A6 | We can reach them cheaply (partners, LinkedIn) | CAC too high for an SME price |

## 9. Development plan (2–4 weeks at 5–8 h/week ≈ 24–32 h)

| Week | Milestone | Acceptance criteria |
|---|---|---|
| 1 | **Spike + skeleton.** Repo, .NET 10 solution, Blazor shell, Postgres via Docker, CI build. Console spike: XLSX in → questions extracted → Claude drafts 20 answers from 2 sample policies with citations | Spike output reviewed on 3 *real* questionnaires (from interviews). Accuracy noted |
| 2 | **Knowledge + questionnaire import.** Upload policies/previous answers, parse to text, store. Upload XLSX, column mapping UI | Can import 3 real-world questionnaire formats without code changes |
| 3 | **Drafting + review.** Background job drafts all answers (batched, cached), review grid with accept/edit, statuses, citations shown | 200-question file drafted in < 5 min. Unsupported questions flagged, not invented |
| 4 | **Export + deploy.** Write answers back into original XLSX, auth, deploy to Azure EU, logging of token cost | A pilot user completes the full workflow on production without help |

Phase 4 (customer validation) starts as soon as week 4 is done. Billing waits until ≥ 2 users say they'd pay.

## 10. Business/legal notes for Denmark (validate with an adviser)

- No company needed to validate. Register a **personlig virksomhed (sole proprietorship)** on virk.dk when invoicing starts. Consider an ApS later for liability.
- **VAT (moms):** registration required once taxable turnover exceeds DKK 50,000 in 12 months ([EU SME VAT](https://sme-vat-rules.ec.europa.eu/national-vat-rules/denmark-sme-rules_en)). B2B EU sales generally use reverse charge. B2C cross-border digital sales above €10k/yr use OSS. Our customers are B2B, so OSS is mostly irrelevant.
- **Employment:** check your JYSK contract for side-business and IP clauses, and avoid targeting JYSK suppliers as customers (conflict of interest).
- **GDPR:** we're a data processor for customer documents. Prepare a DPA, sub-processor list (Azure, Anthropic) and retention policy before the first pilot.
