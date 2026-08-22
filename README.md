# Civic Compute Framework

**A policy framework for municipal compute rights, sovereign model governance, and accountable AI in public services.**

→ [View the Framework Website](https://dicemanorama.github.io/Civic_Compute_Framework) 

---

## What This Is

Government at every level is beginning to rely on AI for public services — permitting, social services, transit, public health, and more. Almost all of it runs on commercial APIs owned by private companies, with no public oversight, no data sovereignty, and no protection against pricing changes, model deprecations, or terms-of-service shifts.

This framework proposes a different path: **municipal AI infrastructure as public infrastructure** — negotiated, owned, governed, and improved by the communities it serves.

The framework is published as a multi-page website at the [GitHub Pages URL above](https://dicemanorama.github.io/Civic_Compute_Framework).

---

## The Core Idea

### Compute as a Permit Condition
Data centers require enormous power grid allocations, water rights, and local permitting goodwill. Municipalities currently hold rare and time-limited leverage over these facilities. This framework argues that a portion of compute capacity should be negotiated as a public benefit during the permitting process — securing the infrastructure cities will need for public AI services before those services are even built.

The April 2026 draft cited hyperscaler capex above $630B. By the August 2026 refresh, current estimates had moved materially higher: Moody's projected roughly $785B in 2026 hyperscaler capex and nearly $1T by 2027, while Goldman Sachs Research estimated global AI investment above $1T in 2026. Morgan Stanley has also described a multi-trillion data-center buildout through 2028. The permitting window remains open, but it is narrowing.

### The True Cost Is Inference
Model development is a one-time capital expense. Inference — every query, every decision, every interaction with a public-facing AI system — is a recurring cost that compounds forever. Locking in compute access now, while leverage exists, hedges decades of operational dependency.

Early data-center Community Benefits Agreements are starting to appear, but they mostly cover money, jobs, water, energy, transparency, and mitigation. Lancaster, Pennsylvania's AI Hub CBA secured $20.25M in community and clean-energy contributions, water limits, public-records treatment, and operating conditions. St. Louis approved a 2026 permit with conditions and a community-benefit framework. These are useful precedents, but they still do not appear to lock in transferable public GPU-hour allocations. That remains the distinctive proposal here.

Source notes for the August 2026 refresh are collected in [UPDATE_LOG.md](UPDATE_LOG.md).

### A Three-Layer Governance Architecture

**Federal** layer: synthesize outcomes, surface best-performing models, maintain an open registry. **State** layer: standardized output schemas, compliance, inter-regional sharing. **Municipal** layer: model development, inference infrastructure, community input.

States define **what** the output must look like. Municipalities decide **how** to produce it. The federal layer learns from what works across all of them. The phased implementation roadmap is [on the Framework page](framework.html).

### Standardized Outputs, Not Standardized Models
Any model that produces a compliant output schema satisfies the requirement. Local governments retain full autonomy over implementation while data flows upward in a consistent format. The interface is standardized; the implementation is not.

### An Evolutionary Open Commons
Over time, real-world performance data surfaces which models work best for which problems. High-performing models are contributed to a shared open registry. Every jurisdiction benefits from every other jurisdiction's improvements — not through mandates, but through demonstrated merit.

---

## What's In the Site

- **Framework** ([framework.html](framework.html)) — three-layer architecture and phased implementation roadmap
- **Compute** ([compute.html](compute.html)) — the permitting leverage argument, sample permit clause language, and inference cost framing
- **Accountability** ([accountability.html](accountability.html)) — community input, representative accountability, and model diffs as civic infrastructure
- **Commons** ([commons.html](commons.html)) — the open model registry, contribution mechanics, and validation criteria
- **Principles** ([principles.html](principles.html)) — the five core principles and responses to common objections
- **Get Involved** ([get-involved.html](get-involved.html)) — how to open issues, propose changes, and share the framework

---

## Democratic Accountability

When the model is the policy, the diff is the platform.

Future elected officials will campaign on specific, auditable proposals: what they would change in the model, what objectives they'd reweight, what outputs they'd require. Unlike today's vague policy promises, these changes are verifiable and trackable. The community — through participatory input processes — sets the objectives and optimization targets before any representative or technologist touches the implementation.

Explainability requirements — what changed and what the downstream effects were — are civic infrastructure, not technical nice-to-haves.

---

## Core Principles

1. **Sovereignty** — Public services must not be architecturally dependent on private interests
2. **Portability** — Standardized outputs, not locked implementations
3. **Legibility** — Citizens can understand, question, and change what the model optimizes for
4. **Evolutionary** — The system learns; better models displace worse ones on merit
5. **Distributed** — No single jurisdiction, vendor, or government layer controls the stack

---

## Status

This framework is in **public draft**. The ideas here are early and intentionally open. The document was refreshed in August 2026 to update facts, numbers, and examples while preserving the original architecture and principles. The goal is to invite reaction, criticism, and improvement from municipal officials, policy researchers, civic technologists, and engaged citizens.

---

## How to Contribute

- **Open an Issue** to propose changes, flag problems, or start a discussion
- **Submit a Pull Request** with edits to any document in this repo
- **Share it** with anyone working on municipal technology policy, data center permitting, or civic AI governance

The site itself is the primary artifact — pull requests to the HTML/CSS are as welcome as edits to the conceptual content.

All contributions are welcome. No technical background required — this is a policy conversation first.

---

## License

Released under [CC0 1.0 Universal](LICENSE) — public domain. Use it, adapt it, build on it, no restrictions.
