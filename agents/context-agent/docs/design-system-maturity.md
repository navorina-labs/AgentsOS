# Design System Maturity for Agents

How ready is a product's design system for agents that build and change UI on
their own? This page turns that question into a score, a level, and the next
step. It is a companion to the [Context OS maturity model](maturity-model.md):
that model measures whether context is routable and verified, this one measures
whether the design system inside that context is something an agent can follow.

Source: Romina Kavcic, "Agentic Design System Maturity Framework", The Design
System Guide, 14 December 2026,
<https://learn.thedesignsystem.guide/p/agentic-design-system-maturity-framework>.
The summary below is written in our own words. The scorecard, reading order,
trust levels and history files come from the article. The level names and the
mapping to Context OS cores are ours.

What the source does not give: it has no numbered levels with formal gates. It
scores eight rows from 0 to 2 and reads the total in three bands. The five
levels below are our interpretation of those bands plus the article's later
steps (trust levels, history files, cost ledger). Some tables in the article are
images; they were read and paraphrased, not copied.

---

## The idea in one paragraph

Decisions, tokens, rules and intent live in one machine readable place (a
knowledge graph or a set of context files). Agents build and change UI from
that place. Rules decide whether a change merges and fixes itself or waits for
a human. Generating components is cheap now; the hard part is writing down what
is right for the product so an agent can find it and apply it.

A quick smoke test from the article: ask an agent to build a settings page with
nothing but the design system as input. Would you trust the result? Would you
let it merge while you are away?

---

## 1. Score the design system (0 to 16)

Eight kinds of intent must become readable by an agent. Score each row.

| # | Intent | Question to ask |
|---|--------|-----------------|
| 1 | Semantic intent | Are tokens, components and variants described, not just defined? |
| 2 | Context | When may a pattern be used, and on which surface? |
| 3 | Layouts | What happens at each breakpoint and on each screen? |
| 4 | Behavior | How does it behave across the product? |
| 5 | Relationships | What connects to what, what goes together? |
| 6 | Rules and boundaries | Which constraints and edge cases are written down? |
| 7 | Product specifics | What differs between products or sub brands? |
| 8 | Decisions and reasons | Is the why behind each decision kept? |

| Score | Meaning |
|-------|---------|
| 0 | Only in people's heads. Nothing written. |
| 1 | Written, but for people: Figma, docs, slides, images. |
| 2 | An agent found the rule and applied it correctly in a test. |

A 2 needs evidence, not belief. Run the same task in several shapes (for a
settings page: the standard case, one with an exception, an empty state, a
complex case) and give 2 only when the agent gets it right every time. Keep
the evidence as a [journey review](ui-journey-review.md) of each test task. Hand the
scoresheet to the whole team; one person's score is biased.

---

## 2. Read the level

| Level | Name | Evidence | What it feels like |
|-------|------|----------|--------------------|
| 0 | Tacit | Most rows score 0 | Agents wander. Every screen needs a human to explain the rules again. |
| 1 | Documented | Mostly 1s, total up to about 8 | Knowledge exists but only for patient people. Agents guess from code. |
| 2 | Readable | Total 9 to 13, rows 1, 6 and 8 at 2 | Agents apply tokens and hard rules, still miss context and layout. |
| 3 | Agent ready | Total above 13, a written reading order, trust levels in place | Agents build standard screens alone and ask when sources disagree. |
| 4 | Governed | Level 3 plus decision and migration logs, measured cost per accepted deliverable, tests that keep 2s at 2 | Agents may fix and merge low risk changes; humans review the rest from a dashboard. |

Levels are cumulative. A product with a total of 14 but no reading order is
still Readable, because the agent does not know which source wins.

---

## 3. How to move up

### From Tacit to Documented

- Write the rules people repeat in review. Start with tokens, spacing, type
  scale and the components used on every screen.
- Collect what old documentation knows. Anatomy drawings, do and don't images
  and Figma annotations are invisible to agents. Describe the useful images in
  text (an agent can draft, a human accepts or rejects each description).

### From Documented to Readable

- Move rules next to the code the agent reads: tokens in one file, one
  document per component with when to use it, when not, and what it pairs with.
- Add working examples: real screens, prototypes, code. One good example saves
  describing the same flow again and again.
- Turn rows 1, 6 and 8 into 2s first. They give the biggest drop in wrong
  output.

### From Readable to Agent ready

- **Write the reading order and the authority rule** in the main repo, so every
  project reads the same order. A typical order: tokens, component docs,
  examples, stories or component code, decisions, then design files for
  exploration only. When two sources disagree: the decision that names this
  exact case beats a general rule; the newer of two decisions wins; code beats
  the design file for what exists today. No answer anywhere means stop and ask.
- **Set trust levels** for what an agent may do alone. Ask three questions per
  task: is the impact small, is it easy to undo, can a check confirm it without
  a human looking? No failed question means it runs alone. One means the agent
  proposes and a human approves the plan. Two or more means human only.

| Trust level | Typical tasks |
|-------------|---------------|
| Runs alone (changes nothing) | Counting, audits, drift reports |
| Suggest, human approves | Token migrations, rebinding to new tokens, docs and descriptions |
| Human only (a gate in the tool) | Any visual change, deleting tokens or components, publishing the library, new tokens or token structure, accessibility trade offs, exceptions, UX and interaction changes, accepting new rules |

- Put the gate in the tool, not in a promise. Example for Claude Code, one line
  per gate: `"permissions": { "ask": ["Bash(git push *)"] }`.
- Move a task up a trust level only after it has been repeated many times with
  good quality.

### From Agent ready to Governed

- Keep two history files in the design system repo:
  - `DECISIONS.md`: what was accepted or rejected and why. Only valuable
    entries. The agent may write them after a human approves the decision.
  - `MIGRATIONS.md`: what changed, what broke, how to roll back.
- Keep a ledger with one row per deliverable (a component, an audit, a token
  migration) and track **cost per accepted deliverable**, not tokens spent.
- Show agent tasks and their status in a dashboard. Chat is fine for asking,
  poor for reviewing and comparing.
- Rerun the scorecard tests after model changes, new patterns or a new sub
  brand. A 2 that is not retested drifts back to 1.

---

## 4. Patterns from popular agent skills

Reviewed on [skills.sh](https://www.skills.sh/) in December 2026, the most
installed design system skills agree with the scorecard and add three practical
habits. Links point to their sources; nothing is copied.

| Pattern | What to do | Scorecard rows | Seen in |
|---------|------------|----------------|---------|
| Three token tiers | Primitive values (raw colors, sizes), semantic tokens that carry meaning (text primary, surface elevated), component tokens for one use (button background). Agents pick semantic tokens; primitives are never used in screens directly. | 1, 6 | [design-system-patterns](https://www.skills.sh/wshobson/agents/design-system-patterns) |
| A design description for agents | One `DESIGN.md` that names each color by role with its exact value, describes shape and depth in plain words, and explains why. Readable by people and models alike. | 1, 2, 8 | [design-md](https://www.skills.sh/google-labs-code/stitch-skills/design-md) |
| Extract before inventing | For an existing product, pull tokens from the live code or site first, then name and document them. Do not start a new palette when one already ships. | 1, 7 | [extract-design-system](https://www.skills.sh/arvindrk/extract-design-system/extract-design-system) |

Two habits from the context engineering side apply to design work too
([context-engineering](https://www.skills.sh/addyosmani/agent-skills/context-engineering)):
load only the relevant part of a spec, not all of it; and end a long session
at a task boundary with a written handoff (scope, status, changed files,
checks run, open questions) so the next session reads files, not memory.

What these skills do not cover: none of them measures whether the agent
actually applied the rules. That is what the 2 in the scorecard is for.

## 5. Where this lives in Context OS

| Article concept | Context OS home |
|-----------------|-----------------|
| Eight intents, reading order, authority rule | [`design-system-core`](../context-os/subcores/design-system-core.template.md) subcore under product-core |
| Tokens and component code locations | technical-core sources table |
| Trust levels and gates | operational-core, plus the agent tool permissions |
| `DECISIONS.md`, `MIGRATIONS.md` | design-system-core sources; drift config can watch both |
| Scorecard tests | eval questions with gold answers per intent row |
| Cost per accepted deliverable | outside Context OS; record in the project's own ledger |

Route design questions ("which button on an empty state?", "may the agent
change the radius token?") to `design-system-core`. Questions about the token
pipeline or build go to technical-core.

## 6. Assessment template

```markdown
## Design system maturity: {product}, {date}

| # | Intent | Score | Evidence (file, or test task and result) |
|---|--------|-------|------------------------------------------|
| 1 | Semantic intent | | |
| 2 | Context | | |
| 3 | Layouts | | |
| 4 | Behavior | | |
| 5 | Relationships | | |
| 6 | Rules and boundaries | | |
| 7 | Product specifics | | |
| 8 | Decisions and reasons | | |
| | **Total** | **/16** | |

Reading order written: yes / no (where)
Trust levels written: yes / no (where)
DECISIONS.md / MIGRATIONS.md: yes / no
Level: Tacit / Documented / Readable / Agent ready / Governed
Next step: {one action from section 3}
```

Mark desk estimates as estimates. A row moves to 2 only after an agent test.
