# RFC-NNNN: <Title — one line, verb first: "Move event pipeline to streaming">

<!--
  rfc-template-enterprise.md · Enterprise edition
  For regulated, multi-team, or platform-level changes that need formal review and sign-off.
  Structure follows the HashiCorp RFC convention (Overview → Background → Proposal → free-form sections)
  and adds the review checklist popularised by the TensorFlow RFC process.
  Startup edition (one page): ../rfc-template.md
  Source: https://github.com/Guidogl/rfc-template
  How to draft it with Claude Cowork: https://academy.claude.com/use-cases/design-doc
-->

**Summary:** One sentence. What this RFC enables.

| | |
| :-- | :-- |
| **RFC #** | NNNN |
| **Status** | WIP · In-Review · Approved · Rejected · Obsolete |
| **Created** | YYYY-MM-DD |
| **Last updated** | YYYY-MM-DD |
| **Owner** | name <email> |
| **Contributors** | name, name |
| **Approvers** | name (Eng), name (Product), name (Security) |
| **Other stakeholders** | teams / people who must be informed |
| **PRD / ticket** | link |
| **Current version** | x.y.z |
| **Target version** | x.y.z |
| **Obsoletes** | RFC-NNNN or "—" |
| **Review deadline** | YYYY-MM-DD |

## Overview

One or two paragraphs explaining what this RFC intends to do. Do not go into *why*, *why now*, or *how* yet — those come below. Anyone opening the document should form a clear understanding of the intent from this section alone.

## Background

At least two paragraphs, up to a page. The guiding test: could a newcomer (new employee, team transfer) read this section, follow the links, and acquire nearly full context on why this change is necessary? If not, it is not full enough.

Link prior RFCs, ADRs, incidents, discussions, and metrics rather than repeating them.

- **Prior art** — RFC-NNNN, ADR-NNNN, external references
- **Current state** — how the system works today (diagram link)
- **Trigger** — what changed that makes this necessary now

## Goals and non-goals

**Goals**

- **G1** — measurable target
- **G2**

**Non-goals**

- **NG1** — explicitly excluded, with a pointer to where it will be handled if anywhere

## Proposal

Given the background above, the solution. An overview of the *how*; details go in the sections that follow.

### Alternatives considered

| Approach | Description | Pros | Cons | Effort | Risk | Verdict |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **A. <Recommended>** | | | | | | ✅ Recommended |
| **B.** | | | | | | ❌ |
| **C.** | | | | | | ❌ |
| **D. Do nothing** | | | | | | ❌ |

### Abandoned ideas

Ideas dropped as the RFC evolved. Do not delete them — future readers walk the same path and fall into the same pitfalls. Record what was tried and *why* it was abandoned.

- **Idea** — why abandoned, date

## Implementation

Rough API changes (internal and external), package/module changes, schema changes, infrastructure changes. The goal is to give reviewers a sense of which subsystems change and the surface area of those changes. Writing this out usually surfaces unknown unknowns before code is written.

### Architecture

```mermaid
flowchart TB
  subgraph Before
    A1[...] --> B1[...]
  end
  subgraph After
    A2[...] --> B2[...]
  end
```

### API and data model

- **Endpoints / interfaces added or changed**
- **Schema changes** — migrations, backfills
- **Backwards compatibility** — what breaks, what is deprecated, deprecation timeline

### Dependencies

- **New dependencies** — libraries, services, vendors, licences
- **Dependent systems** — what consumes this and how it is affected; how completeness was verified

## User experience

Required if the change is user-visible: external API, configuration format, CLI output, UI. Explain the changes, impacts to workflow, and impacts to compatibility. Reviewers should check whether the proposed UX *feels* like the product (naming, flag conventions, error formats).

- **CLI / API surface**
- **Configuration**
- **UI** — collaborate with design; link wireframes or a separate UI RFC if substantial

## Security, privacy, and compliance

- **Threat model** — new attack surface, trust boundaries crossed
- **Data classification** — PII / PHI / financial data touched; residency constraints
- **AuthN / AuthZ** — changes to identity, permissions, secrets handling
- **Compliance** — SOC 2, ISO 27001, GDPR, HIPAA, PCI, or internal policies affected
- **Audit** — what is logged, retention

## Performance and scalability

- **Expected impact** — latency, throughput, memory, storage, cost per unit
- **Capacity** — load assumptions and headroom
- **Verification** — benchmarks or load tests that will confirm the expectation

## Reliability and operations

- **Failure modes** — what breaks, blast radius, degradation behaviour
- **Observability** — metrics, logs, traces, dashboards, alerts added
- **On-call impact** — runbook changes, new alerts, ownership
- **SLO impact**

## Rollout and migration

- **Phases** — dark launch → internal → % rollout → GA, with exit criteria per phase
- **Feature flags / kill switch**
- **Data migration** — order, backfill, dual-write period
- **Rollback plan** — trigger conditions and procedure; state explicitly if irreversible
- **Communication** — release notes, customer notice, deprecation notice

## Cost

- **Build** — engineering time by team
- **Run** — infrastructure and vendor cost delta, per month
- **Opportunity** — what is not being built instead

## Testing strategy

- **Unit / integration / end-to-end** — what is added
- **Compatibility tests** — old clients against new servers and vice versa
- **Chaos / failure injection** — if applicable

## Timeline and ownership

| Milestone | Owner | Target date | Status |
| :-- | :-- | :-- | :-- |
| RFC approved | | | |
| Phase 1 | | | |
| GA | | | |

## Open questions

Seed with questions requiring reviewer feedback. Mark each resolved with the answer and date.

- [ ] **Q1** — owner
- [ ] **Q2** — owner

## Approval

| Role | Name | Decision | Date | Notes |
| :-- | :-- | :-- | :-- | :-- |
| Engineering | | Approve / Request changes | | |
| Product | | | | |
| Security | | | | |
| Architecture | | | | |

## Revision history

| Version | Date | Author | Change |
| :-- | :-- | :-- | :-- |
| 0.1 | YYYY-MM-DD | | Initial draft |

## Appendix

Supporting material: benchmark data, full diagrams, meeting notes, glossary.
