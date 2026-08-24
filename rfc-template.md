# RFC-NNNN: <Title — one line, verb first: "Move event pipeline to streaming">

<!--
  rfc-template.md · Startup edition
  Lightweight design doc for teams that ship weekly. One page, two-hour write.
  Enterprise edition (governance, compliance, sign-off): templates/rfc-template-enterprise.md
  Source: https://github.com/Guidogl/rfc-template
  How to draft it with Claude Cowork: https://academy.claude.com/use-cases/design-doc
-->

| Field | Value |
| :-- | :-- |
| **Status** | Draft · In review · Accepted · Rejected · Superseded |
| **Author** | name <email> |
| **Reviewers** | name, name |
| **Created** | YYYY-MM-DD |
| **Decision by** | YYYY-MM-DD (leave blank if no deadline) |
| **Discussion** | link to PR / issue / thread |
| **Supersedes** | RFC-NNNN or "—" |

## Summary

One or two paragraphs. What are we going to do and why does it matter? A reader who stops here should still understand the intent. No "how" yet.

## Problem

What hurts today, for whom, and what evidence do we have? Link the incident, the metric, the customer thread. A new hire should be able to read this section and understand why the change is needed without asking anyone.

## Goals and non-goals

**Goals**

- **Goal 1** — measurable if possible ("p95 ingestion latency under 2 s")
- **Goal 2**

**Non-goals**

- **Explicitly out of scope** — say what this RFC will *not* do, so reviewers stop asking

## Proposal

The recommended approach in enough detail that someone else could build it. Cover the shape of the change: components touched, data flow, API or schema changes, rollout order. Diagrams welcome (Mermaid renders on GitHub).

```mermaid
flowchart LR
  A[Producer] --> B[Stream]
  B --> C[Consumer]
```

## Alternatives considered

Two or three real options, including the one you are recommending. This is the section reviewers read most.

| Approach | Pros | Cons | Cost / effort | Verdict |
| :-- | :-- | :-- | :-- | :-- |
| **A. <Recommended>** | | | | ✅ Recommended |
| **B.** | | | | ❌ Rejected — why |
| **C. Do nothing** | Zero effort | Problem persists | — | ❌ |

## Trade-offs and risks

What gets worse if we do this? What could go wrong, how likely is it, and what is the mitigation?

- **Risk** — likelihood · impact · mitigation

## Rollout

How does this land safely? Feature flag, migration steps, backfill, rollback trigger. If it can't be rolled back, say so.

## Open questions

Things only a reviewer or stakeholder can answer. Remove each one as it is resolved.

- [ ] Question — owner
- [ ] Question — owner

## Decision log

| Date | Decision | By |
| :-- | :-- | :-- |
| YYYY-MM-DD | Draft opened | author |

<!--
  Drafting with Claude? Paste this in the chat bar with this file in your working folder:

  "Write a design doc for <change>. Look up prior art and architecture constraints,
   then draft the proposal in rfc-template.md: problem, goals and non-goals,
   two or three approaches with trade-offs, the recommendation, and open questions.
   Flag anything you're not confident about. I'll fill in the parts only I know."
-->
