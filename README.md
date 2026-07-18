# Reference Architecture for an AI-Native GTM Engineering Platform

<!-- portfolio-status -->
**Status:** Architecture contract — the design and invariants of a system that runs GTM for ~35 client workspaces in production. The reusable layers are published as standalone reference implementations (linked below); tenant data, provider adapters, and company-specific policy stay private. · **[Portfolio map ›](https://github.com/kkrlstrm)**

> This repository publishes the **contract, not the implementation**: how the layers of a
> governed, AI-native GTM system compose, and the invariant each one is responsible for.
> Anyone can automate a GTM task. This is the production layer *around* those tasks.

**The general pattern:** production architecture for **deterministic systems built around probabilistic models**. Go-to-market is the proving ground — a demanding, real-money domain — but every control plane below is a general answer to the same question: *what deterministic layer does a probabilistic model need around it to run in production?*

> **The human half:** this repo is the systems contract. How you set up and lead a *team* that runs these systems is its counterpart — the [gtm-engineering-operating-model](https://github.com/kkrlstrm/gtm-engineering-operating-model). Architecture and operating model are the two faces of the same function.

---

## The thesis

An agent that drafts an email, enriches a lead, or updates a graph is the easy 80%. The 20% that decides whether you can actually run it against revenue is everything around the task:

- Who is this tenant, and can the model leak or hallucinate its way into another one?
- Is this call *allowed* to run on a cheaper model, or is that a silent quality downgrade?
- Did this write corrupt durable memory, and can we prove what changed?
- Which mistakes does this agent actually repeat, and which are irreversible?
- When did a "campaign brief" become spend, and who approved it?

Most GTM automation answers none of these. This architecture is a stance on all of them: **deterministic code owns consequences; the probabilistic model owns content.** The sections below define each control plane, the single invariant it enforces, the failure mode it prevents, and the reference implementation that embodies it.

---

## The system, as control planes

```
                          ┌──────────────────────────────────────────────┐
   plain-English brief ──▶│  INTELLIGENCE & TARGETING                     │
                          │  gtm-research  ·  gtm-pipeline                 │──▶ sequencer-ready list
                          └───────────────────────┬──────────────────────┘
                                                  │  passes through
                          ┌───────────────────────▼──────────────────────┐
                          │  CHANNEL INFRASTRUCTURE                        │
                          │  gtm-deliverability (recipient-side control)   │──▶ staged rollout plan
                          └───────────────────────┬──────────────────────┘
   ── every layer above runs inside the control planes below ──
                          ┌───────────────────────▼──────────────────────┐
   observe ─────────────▶│  OBSERVABILITY   cc-logger · codex-logger      │
                          ├──────────────────────────────────────────────┤
   enforce ─────────────▶│  EXECUTION CONTROL   agent-guard · codex-guard │
                          ├──────────────────────────────────────────────┤
   govern economics ────▶│  POLICY / EVAL GATE   model-eval-gate          │
                          ├──────────────────────────────────────────────┤
   govern memory ───────▶│  KNOWLEDGE GOVERNANCE   knowledge-graph-governance
                          ├──────────────────────────────────────────────┤
   isolate ─────────────▶│  PLATFORM ARCHITECTURE   agent-tenancy         │
                          └──────────────────────────────────────────────┘
```

The GTM motion (top two planes) is what a customer sees. The bottom five are the reason it can run unattended: telemetry feeds controls, controls enforce recovery-first guardrails, and three governance gates sit under everything — model economics, durable memory, and tenant isolation.

---

## The layers and their contracts

Each layer owns exactly one invariant. That's the point — a control plane that owns two things owns neither.

| Layer | The invariant it enforces | Failure mode without it | Reference implementation |
|---|---|---|---|
| **Intelligence** | Every returned fact carries the source that proves it; spend escalates only when free rungs fail | Unverifiable enrichment; runaway API cost | [gtm-research](https://github.com/kkrlstrm/gtm-research) |
| **Targeting** | Targeting judgment is encoded as portable config, not trapped in one operator's head or one vendor's UI; spend and sending sit behind human gates | Un-repeatable lists; provider lock-in; silent under-sourcing | [gtm-pipeline](https://github.com/kkrlstrm/gtm-pipeline) |
| **Channel infrastructure** | Rollout is shaped by the infrastructure *receiving* the mail and by account concentration — before the first send | Blocked domains; outreach that resembles a coordinated blast | [gtm-deliverability](https://github.com/kkrlstrm/gtm-deliverability) |
| **Observability** | Every prompt, sub-agent, tool call, and failure is recorded — the process, not just the output | Silent workflow drift; no evidence to optimize or guard against | [cc-logger](https://github.com/kkrlstrm/cc-logger) · [codex-logger](https://github.com/kkrlstrm/codex-logger) |
| **Execution control** | Recoverable mistakes get a nudge; only irreversible actions are hard-blocked; a guard bug never wedges a session | Over-blocking that stalls agents, or under-blocking that lets damage through | [agent-guard](https://github.com/kkrlstrm/agent-guard) · [codex-guard](https://github.com/kkrlstrm/codex-guard) |
| **Policy / eval gate** | A call may run on a cheaper model only if an eval on real data earned that exact task a mode; everything else is refused | Quiet quality downgrade on the 20% a cheap model fails | [model-eval-gate](https://github.com/kkrlstrm/model-eval-gate) |
| **Knowledge governance** | Every durable write is validated against a controlled vocabulary, versioned, provenance-stamped, and appended to a hash-chained audit — before it reaches the graph | Taxonomy drift, phantom nodes, silent overwrites, un-auditable memory | [knowledge-graph-governance](https://github.com/kkrlstrm/knowledge-graph-governance) |
| **Platform architecture** | The model never constructs a tenant id, path, namespace, or credential; deterministic code resolves the tenant and mints scoped, content-only capabilities | Cross-tenant leakage and hallucinated identifiers | [agent-tenancy](https://github.com/kkrlstrm/agent-tenancy) |

---

## Cross-cutting principles

The layers differ, but they're built on the same seven commitments. These are the architecture's actual point of view.

1. **Deterministic code owns consequences; the model owns content.** Tenant routing, resource ids, and credentials are resolved before the agent runs. The model sees `get("welcome")`, never a tenant id it could hallucinate or leak.
2. **Refuse by default, prove to allow.** Cheaper models, novel graph writes, and unproven shortcuts don't get the benefit of the doubt. A permission is earned by an eval on real data and is reversible when the evidence goes stale.
3. **Grow controls from telemetry, not imagination.** Guardrails start as monitor-only rules derived from failures that *actually* recurred in real runs — then get promoted. Guardrails written from "what might go wrong" over-block and under-cover.
4. **Fail open for guards, fail closed for policy.** A guard bug must never wedge a session (`exit 0` on any unexpected error). A malformed policy file must refuse everything rather than route on garbage. The direction of failure is chosen per layer, deliberately.
5. **Human gates on spend and irreversibility.** Money and unrecoverable actions cross an explicit approval boundary. Everything recoverable stays fast and unattended.
6. **Provenance and audit are not optional.** Every binding, every fact, every durable write carries owner + run id + timestamp, and the audit trail is tamper-evident. "What changed and why" is always answerable after the fact.
7. **Cost is a first-class control.** Research spends the cheapest rung that works; delegation is gated on economics *and* proven quality. Cost isn't a footnote — it's designed into the waterfall and the gate.

---

## Contract vs. implementation — the deliberate boundary

This repo is the **architecture contract**. The public reference implementations linked above isolate the reusable patterns. What stays private is intentional, not missing:

- **Tenant data & client datasets** — the ~35 workspaces the production system serves.
- **Provider adapters** — the specific vendor integrations behind each swappable capability.
- **Company-specific policy** — the eval verdicts, allowlists, controlled vocabularies, and routing rules tuned to one business.
- **The orchestration system** — the private runtime that wires all of this into a running GTM operation.

Publishing the contract and the reference implementations — while keeping the tuned policy and data private — *is* the architecture: reusable patterns and encoded judgment, cleanly separated.

---

## How to read this portfolio

- Start here for the **system view** — how the pieces compose and what each guarantees.
- Each layer's repo has the **runnable reference implementation**, a design-decisions section, and a safety/failure model.
- The **[profile & portfolio map](https://github.com/kkrlstrm)** groups every repo by layer with maturity labels.

---

*Maintained by [Kai Karlstrom](https://github.com/kkrlstrm). This is a living contract — it tracks the private system it's extracted from as that system evolves.*
