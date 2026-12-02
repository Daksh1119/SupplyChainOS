# SupplyChainOS

**Enterprise Procurement Intelligence Platform** --- a local-first,
free-only data engineering project.

## Purpose

Demonstrate end-to-end engineering through public procurement data and
clearly labelled synthetic operational workflows. This is a portfolio
engineering system, not a commercial product or a claim to possess
private enterprise transactions.

## Project status

**Planning / Phase 0.** No infrastructure should be described as
implemented until it has been built and tested.

## Read these documents

-   [`PLAN.md`](PLAN.md) --- single source of truth for scope, phases,
    priorities and operating constraints.
-   [`ARCHITECTURE.md`](ARCHITECTURE.md) --- technology choices, data
    flow and hardware-aware deployment model.
-   [`REQUIREMENTS.md`](REQUIREMENTS.md) --- functional requirements and
    measurable acceptance criteria.

## Non-negotiable constraints

-   Free/open-source tools and free tiers only; no mandatory paid
    service or API.
-   Local execution is the primary path; cloud is optional and must be
    verified for billing risk.
-   Windows host, WSL2/Ubuntu, 16 GB RAM, 512 GB SSD, Intel i5-13420H,
    integrated GPU.
-   Public data and synthetic operational data must remain
    distinguishable.
-   No unsupported claims about production scale, availability or
    performance.

## Working rules

Add no technology without a requirement. Record major decisions in the
relevant section of `PLAN.md` or `ARCHITECTURE.md`. Keep this repository
intentionally small: these four Markdown files are the maintained
project documentation set.
