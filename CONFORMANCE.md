# Conformance gate — anti-drift process for AI-maintained repos

When a repo is maintained by AI agents, process drift is the default outcome. An
agent will claim it followed the rules without actually doing so. CI enforces
technical invariants (tests, lint, build), but *process* invariants — UX
discipline, architecture boundaries, security checks — have no mechanical
enforcement.

This pattern closes that gap. It was proven on [pointliner](https://github.com/zntznt/pointliner)'s
UX governance system and is available for any other repo that grows complex
enough to need it.

## When to use this

Not every repo needs a conformance gate. Apply it when:

- The repo is maintained primarily by AI agents
- It has fragile invariants that code review alone cannot catch (architecture
  boundaries, UX principles, security, data-model contracts)
- It already has a written standard document the checklist can derive from
- The cost of a violation (silent regression, user harm, data loss) exceeds the
  friction of the gate

Do not add a gate to a repo that is simple enough to be protected by its
CLAUDE.md and test suite alone. The gate is friction, and friction should be
proportional to risk.

## The three components

### 1. A written standard

A document that says what "good" looks like. For pointliner this is
`guidance/ux-discipline.md` — the five principles, keyboard grammar, vocabulary,
pattern catalog. Every checklist item in the gate derives from a line in this
document.

### 2. A conformance checklist

A document (typically `guidance/<domain>-definition-of-done.md`) that lists the
specific items the agent must verify. Each item cites the rule it enforces. Not
every item applies to every change — items can be marked N/A with a reason.

### 3. A CI gate

A GitHub Actions workflow that mechanically checks the PR body for a
conformance statement. The CI does **not** check truth — it only checks
**presence**:

- The statement exists (starts with the expected prefix)
- No placeholders remain (`<how>`, `<change>`, etc.)
- Every required line carries a verdict (✅ or N/A)

Truth verification is the human reviewer's responsibility. The CI only ensures
the agent *attempted* the checklist.

## How it works against LLMs

LLMs have three vulnerabilities this pattern exploits:

1. **Confident fabrication.** An agent will say "I followed the process" without
   doing it. But it cannot fabricate a structured, parseable statement — the CI
   catches unfilled placeholders.

2. **Lazy compliance.** An agent will skim the guidance docs and claim it read
   everything. The gate forces it to answer specific questions about specific
   principles — it has to actually consult the standard document to know what
   each item means.

3. **No self-admission of gaps.** An agent will not voluntarily file a bug
   against its own work. The gate forces explicit N/A declarations with reasons,
   and any deferred non-conformance gets filed as a tracked issue — the gap is
   documented, not silently buried.

## Setup

1. Copy `workflows/conformance-gate.yml` from this repo to your repo's
   `.github/workflows/` directory (or call it as a reusable workflow).

2. Write a standard document and a conformance checklist specific to your
   repo's domain.

3. Add a PR template (or instruction in CLAUDE.md) requiring the conformance
   statement in the PR body.

4. Test: create a PR without the statement and verify CI blocks it.

## Example: pointliner's UX conformance gate

**Standard:** `guidance/ux-discipline.md` — five principles (P1–P5), keyboard
grammar, vocabulary, pattern catalog.

**Checklist:** `guidance/ux-definition-of-done.md` — 30+ specific items across 7
sections, each citing the rule it enforces.

**CI:** `ux-conformance.yml` — checks the PR body for a "UX Conformance" block
with ✅ or N/A on each of P1–P5, no `< >` placeholders, or the escape hatch
`UI: none`.

**Statement template:**
```
UX Conformance — <change>
P1 ✅ <how>   P2 ✅ <how>   P3 ✅ <how>   P4 ✅ <how>   P5 ✅ <how>
New non-conformances filed: UXP-NN | none
Acceptance tests: pass    Regression: tests green · touch · OPML
```

## Candidates for adoption

| Repo | Invariant | Domain |
|------|-----------|--------|
| pointliner | P1–P5 UX principles | UX (adopted) |
| vaultcrawl | LLM can never move a number | Architecture |
| simulations | Model/engine is DOM-free | Architecture |
| steelman | Zero false accusations | Calibration |
| timecards | Core is the spec; interfaces are thin wrappers | Architecture |
| hive | RLS is the security boundary | Security |
| termdecks | Section → cards is N:1, never 1:1 | Data model |
