# HB-Eval — Unified Agent Lifecycle & Operational Reliability Platform
Version 1.0 | 2026-12-07 | Master implementation plan
Status: scope approved by founder's direction; implementation and numerical gates require evidence. This is a plan, not a release claim.
Canonical entry point for all new platform work. Supersedes the earlier HB-N01–N11 sequencing, not existing research, R1–R10 contracts, published results, or working functionality.

## Mission and product boundary
HB-Eval Technology LLC aims to become a leading independent platform for designing, importing, hosting, integrating, operating and governing AI agents, distinguished by operational reliability, enforceable actions, verified recovery and auditable evidence. Leadership is an aspiration, not a current claim. Build/Import are acquisition channels; hosting/operations and reliability/enforcement are retention and monetization. Support individual developers, SMEs, agent agencies/MSPs and enterprise teams. Native single- and multi-agent development, visual and code authoring, external agents, managed hosting, hybrid and self-hosted are all in final scope. Do not build a replacement general-purpose LangGraph/CrewAI engine: reuse compatible runtimes under an open contract. No forced model vendor or HB-specific runtime lock-in; export configuration and code.

## Source and existing assets
Founder-supplied 16-page Arabic vision, "تصور منصة HB-Eval الكاملة" (2026-12-07), pp.1–5 customer paths, hosting A/B/C and provider integrations; pp.6–9 six subsystems and capability matrix; pp.10–12 shared core and staged execution; pp.13–16 commercial tiers, interoperability, risk and positioning. Earlier strategic review adds external action integrity, closed-loop recovery and comparison gates. No novelty claim without prior-art and experiments.
Platform snapshot main 7af8230999a4156bc9caaf96eb12d5c55af8c985: Next.js 14.2.10, TypeScript, Supabase, agents/provision/rename/rotate, monitoring, evaluate, signed passport UI, account export/delete, audit route, billing waitlist and existing /dashboard/studio is a fault preview, NOT an agent builder. migration_platform.sql is a user-owned agent migration, not proof of current live DB schema. Preserve these routes and functionality; inspect live schema read-only before new migrations. See https://github.com/hb-evalSystem/hbeval-platform/tree/7af8230999a4156bc9caaf96eb12d5c55af8c985
Research: https://github.com/hb-evalSystem/HB-System — PEI, FRR, IRS, TI, CSI, research data and reproducibility limits; Adapt-Plan, EDM, HCI-EDM are research assets, not automatic production capabilities.
Python: https://github.com/hb-evalSystem/sdk — SDK 2.13.0 source, R1–R10, evidence E0/E1/E2, adapters, CI gates, fault injection, local cooperative halt, R8 two-process harness 37/37 and 1,141 tests/95% coverage reported by release notes, not independently rerun. Confirm actual package distribution/tag before pinning. JS: https://github.com/hb-evalSystem/hb-eval-sdk-js — narrower surface, cooperative halt; no assumed parity.
Gateway: https://github.com/bait-alkhadamat/hbeval-reliability-os — encrypted evaluation, EDM/explain, monitoring, passport, MCP/OAuth, enforcement decide/result/evidence off by default. Wire 2.8.0 vs measurement 2.7.0 per docs; verify deployed versions. Do not claim R8 production proof, predictive metrics, independent certification or full rollback. Existing v2 artifacts may lack signed/anchored persistence; verify separately.
Current baseline is source inspection, not a runtime audit; no code tests were executed for this plan.

## Fixed architecture
Six product systems: Agent Studio (build/import/export); Runtime Gateway (runs/sessions/state/budgets); Adapter Layer; Reliability Engine; Policy & Enforcement Engine; Evidence & Audit Layer. Cross-cutting Control Plane owns registry, tenant RBAC, approvals, policy versions, fleet operations, deployments, usage. Hosting is separate data plane (isolated workers), not execution in Next.js or Gateway API processes. Existing Supabase/Redis/Gateway/Vercel architecture retained pending audit; hosting platform choice follows benchmark and security review. Keep dashboard/BFF separate from authoritative decisions, workers and secret broker. See ARCHITECTURE.md.

## Execution sequence and dependencies
All phases below required for full product; early stages usable, not substitute for final vision. P00 -> P01 -> P02/P03 -> P04/P05/P06 -> P07 -> P08 -> P09; P10 research starts P00 and closes after P09. P11 commercialization prepared throughout, launch after relevant gates.
| Phase | Workstream | Required exit | Depends |
|---|---|---|---|
| P00 | Audit, inventory, prior plans and baseline | immutable snapshots, live topology/schema/CI evidence, gap ledger, baseline preserved | none |
| P01 | Shared platform foundation | tenant isolation, identity, versioned registry, contracts, runs, approvals, audit and metering verified | P00 |
| P02 | External Connect & direct providers | modes B/C and initial HTTP + OpenAI Responses + Anthropic Messages end-to-end with explicit control scope | P01 |
| P03 | Native Agent Studio | build, import, version, test, deploy, export and single/multi-agent templates | P01,P02 |
| P04 | Operational reliability & observability | fault/replay/canary/regression, metric provenance, alerts, CI gate and passports | P01,P02 |
| P05 | Independent enforcement & safe recovery | protected boundary, durable action ledger, approvals, crash/reconciliation/compensation evidence | P01,P02,P04 |
| P06 | Framework ecosystem | all ten requested adapters or transparent limited-mode status; compatibility and capability evidence | P02,P05 |
| P07 | Managed hosting & hybrid/self-hosted | sandbox, worker isolation, secrets, egress, quotas, lifecycle and incident drill | P01,P05,P06 |
| P08 | Integrated product UX & operations | build/import/host/observe/control/recover/verify journeys, fleet, docs, support | P03–P07 |
| P09 | Comparative validation & pilot | independent review, security/load/cost/effectiveness report and paid pilot evidence | P08 |
| P10 | Research and differentiation | prior art, preregistered fair comparisons, raw results, reproducible paper | P00,P09 |
| P11 | Commercial launch & growth | billing and unit economics, terms, support, rollout/rollback and partnership distribution | P09; P10 required for scientific superiority claim |
Detailed subtasks in WORKSTREAMS.md; measurable closure gates in VALIDATION.md; commercialization in COMMERCIAL.md; execution state in STATUS.md.

## Mandatory operating rules
- No silent scope reductions or changing gates after results to manufacture success; failed gates remain open with root cause, new hypothesis, retest; founder approves material scope or cost changes.
- Work one vertical slice across repositories at a time, use feature branches (platform/pXX-short-name, equivalent SDK/Gateway branches), linked PRs, review, green CI, staging tests and reversible migration; main only after review. No public production behavior change until appropriate gate. Never commit customer code/data/secrets. No new paid infrastructure without founder approval. Docs-only plan is not runtime implementation.
- Every subtask records owner role, dependencies, status, commit, commands, test artifacts, risks and exit result in STATUS.md/evidence. Distinguish NOT_STARTED, IN_PROGRESS, BLOCKED, VERIFIED_STAGING, VERIFIED_PRODUCTION. Never mark verified based on README.
- Hard policies outrank statistical scores and model recommendations. Never equate cooperative halt with independent enforcement; distinguish observed/detected-after/blocked-before/human-approved/unable-to-intercept. Report unknown and uncovered pathways. Never claim guaranteed security or universal rollback.
- Maintain backward compatibility and prior research comparability. P00 must inventory any plans in other repositories; no historical plan is deleted. Record crosswalk old HB-N01→P00; N02→P05; N03→P01; N04→P02/P06; N05→P05; N06→P03; N07→P07; N08→P08; N09→P09; N10→P11; N11→P10.
- Initial engineering task P00.1: inventory actual deployed commits/packages/schemas, CI status and cross-repo docs; create baseline report; do not begin broad implementation before P00 closure.
