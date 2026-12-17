# Design System Core Template

**Parent:** product-core

## Metadata

| Field | Value |
|-------|-------|
| id | design-system-core |
| version | 0.1.0 |
| parent_core | product-core |
| project | {PROJECT_NAME} |
| token_estimate | {N} |
| maturity_level | {Tacit / Documented / Readable / Agent ready / Governed} |
| maturity_score | {N}/16, assessed {DATE} |

---

## Purpose

Design decisions an agent needs to build or change UI without guessing: tokens,
components, patterns, rules, and who may change what. Scoring and levels:
[design-system-maturity.md](../../docs/design-system-maturity.md).

---

## Scope

### In Scope

- Tokens and their meaning (not only values)
- Components: when to use, when not, what they pair with
- Layout rules per breakpoint and screen type
- Behavior across the product (states, motion, empty and error states)
- Product or sub brand differences
- Reading order and authority rule
- Agent trust levels for design changes
- Design decisions and migrations

### Out of Scope

- Token build pipeline and component code internals → Technical Core
- Onboarding flow content → Onboarding Core
- Brand strategy and marketing copy → Business Core
- CI gates and release process → Operational Core

---

## Reading Order

Read sources in this order. Stop at the first that answers the question.

| # | Source | Path | Use for |
|---|--------|------|---------|
| 1 | Tokens | {path} | Values. Never invent one. |
| 2 | Component docs | {path} | When to use, when not, pairings |
| 3 | Examples | {path} | Real screens, page structure, navigation |
| 4 | Stories or component code | {path} | How it looks and behaves today |
| 5 | Decisions | {path}/DECISIONS.md | Why it is the way it is |
| 6 | Design files | {link} | Exploration only |

### When Sources Disagree

1. A decision that names this exact case beats a general rule.
2. Two decisions on the same case: the newer one wins.
3. Code beats design files for what exists today.

No answer in any source: stop and ask a human.

---

## Intent Scorecard

0 = only in heads, 1 = written for people, 2 = agent applied it in a test.

| # | Intent | Score | Evidence |
|---|--------|-------|----------|
| 1 | Semantic intent | | |
| 2 | Context of use | | |
| 3 | Layouts | | |
| 4 | Behavior | | |
| 5 | Relationships | | |
| 6 | Rules and boundaries | | |
| 7 | Product specifics | | |
| 8 | Decisions and reasons | | |

---

## Agent Trust Levels

| Level | Tasks | Gate |
|-------|-------|------|
| Runs alone | {audits, drift reports, counts} | none, read only |
| Suggest, human approves | {token rebinding, migrations, docs} | plan reviewed before apply |
| Human only | {visual changes, deletions, new tokens, exceptions, new rules} | {tool permission or CI rule} |

Rule: small impact, easy to undo, checked by a test. Each failed question moves
the task one level toward human only.

---

## Invariants

- {Rule that must never break, e.g. spacing only from tokens}
- {Rule, e.g. accessibility contrast floor}

---

## Sources

| Reference | Description |
|-----------|-------------|
| {path}/DECISIONS.md | Accepted and rejected decisions with reasons |
| {path}/MIGRATIONS.md | What changed, what broke, how to roll back |
| | |

---

## Typical Outputs

- A screen built from existing tokens and components
- A drift report between design files, docs and code
- A proposed token migration with rollback steps
- An updated maturity scorecard
- A [journey review](../../docs/ui-journey-review.md) of real captures for a changed flow
