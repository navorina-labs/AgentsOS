# UI Journey Review

How an agent shows what it built: one interactive canvas of real screens
joined by the actions that lead between them, with branches for errors,
empty states and retries, plus a short evidence index that says what was and
was not verified. It replaces static flow boards (Miro style boards, design
files) as the review step after UI work.

Tool: [OffloopHQ/ui-journey-review](https://github.com/OffloopHQ/ui-journey-review)
(MIT, Python 3.10+, no dependencies, works offline in any repository). Install
it as an agent skill:

```bash
npx skills add OffloopHQ/ui-journey-review --skill ui-journey-review
```

This page is our practice around the tool: when to use it, what counts as
evidence, and how the result connects to Context OS cores. For the file format
and commands, read the skill's own `references/` after install.

---

## Why it beats a flow board

| Flow board | Journey review |
|------------|----------------|
| Drawn before or beside the product; can drift from what ships | Built from captures of the running product at a named revision |
| Happy path, errors often missing | Every action has a destination or an explicit "unverified" mark |
| No record of what was checked | `REVIEW.md` lists revision, device, theme, locale, fixtures, gaps |
| Hard for an agent to update | Journey JSON is data; the agent regenerates the canvas |
| One theme, one viewport | Light and dark pair for every screen, wide and narrow checks |

A board is still fine for planning a flow that does not exist yet, after
[UI research](ui-research.md) has settled the pattern. Once code
exists, the review is the canvas built from it.

## When to use it

- After any change that adds or alters a user visible flow: before asking for
  review, before a PR is called done.
- When asked "show what you built", "map this journey", "how does signup
  work today".
- Before and after a UI change: capture the baseline first, repeat the same
  scenarios afterwards, embed the pairs in `REVIEW.md`.

Not for: a single static screen with no actions, copy edits, or work with no
runnable build (say so instead of drawing a hypothetical flow).

## Evidence rules

1. **Capture the real thing.** Running app, simulator, or a fixture that
   renders the real components. Never redraw screens, generate images, or
   invert a light capture to fake dark mode.
2. **Shortest complete path first.** Entry to result on the main spine. Add a
   branch only where behavior really differs: account state, permission,
   empty, loading, error, cancel, retry.
3. **Label what you did not see.** Observed, confirmed in source, required
   by spec, and assumed are four different things. A source read proves a
   branch exists, not how it looks.
4. **Fixtures prove presentation, not delivery.** A fixture screen does not
   prove that email arrived, billing charged, or data persisted.
5. **Error color only for real failures.** A normal "no" or a successful
   retry stays neutral.
6. **Reviewing is not publishing.** Inspect pixels, text, URLs and file
   names for private data before sharing an export outside the team.

## Review lenses

For each relevant lens, record checked, mismatch, unverified or not
applicable, naming the equivalent surface you compared with.

| Lens | Look at |
|------|---------|
| Entry | Trigger, pressed feedback, how it opens, dismiss and return |
| Loading | First load, refresh, partial load, layout shift |
| Empty | No data, no results, no permission, done, error as separate states |
| Actions | Role, hierarchy, shared component, keyboard |
| Scrolling with a fixed header | Long titles, top, middle, end |
| Icons and color | Meaning, disabled and destructive states, both themes |

A mismatch is reported with: what was seen, the comparable surface, the
expectation, the cause or the evidence gap, the proposed fix.

## Where it lives in a project

```
reviews/<task>/
  spec.json        concise input the agent writes
  journey.json     generated, validated (checksums, light and dark pairs)
  assets/          original captures, never overwritten
  site/            static export, opens offline
  REVIEW.md        evidence index with embedded key screens
```

Keep the folder per task. Mark superseded captures instead of replacing
them. A successful build validates structure and checksums only; it is not
proof that the product journey is complete.

## How it connects to Context OS

| Context OS piece | Role of the journey review |
|------------------|----------------------------|
| [design-system-core](../context-os/subcores/design-system-core.template.md) | Screens are checked against the reading order; mismatches become decisions or fixes |
| [Design system scorecard](design-system-maturity.md) | A row scores 2 only with evidence; a journey review of the test task is that evidence |
| product-core | The journey is the current truth for "how does this flow work"; link the latest review as a source |
| operational-core | Add "journey review for user visible changes" to the definition of done if the team adopts it |

Agent trust level: building a review is read only and runs alone. Changing
the product because of a finding follows the normal trust rules.
