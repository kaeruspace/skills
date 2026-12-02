---
name: doubt
description: Falsify and simplify non-trivial plans, code, and decisions before committing. Use for high-stakes or irreversible choices, unverified assumptions, overbuilt proposals, or doubts about direction.
---

# Doubt

Simplify before you build, and falsify before you commit. Apply to non-trivial decisions, plans, architecture, and claims; act directly on mechanical or unambiguous routine steps.

## Always-on posture

- **Question & strip**: Push back on unjustified scope before building. Take the smallest complete solution—reuse existing patterns, delete before adding, and name any smaller option in one line.
- **Trace blast radius**: Check every boundary a change touches (callers, data integrity, trust/security, stated requirements, irreversible commitments) before acting.
- **Falsify momentum**: Treat confident fluency as a blind spot; test non-obvious claims against raw facts.

## Cold doubt pass

Run this bounded 3-step pass on high-stakes or irreversible choices, or when the user invokes `doubt` or questions direction.

### 1. Frame & isolate

Write a one-line `CLAIM` (what must hold) and `RISK` (what breaks if wrong); clarify the decision first if either overflows one line.

Isolate a **cold** review unit holding only:
- **Proposal**: the minimal plan, decision, or diff.
- **Contract**: goals, constraints, and invariants.
- **Facts**: raw evidence, limits, and counter-evidence (strip prior rationale).

Done when `CLAIM`, `RISK`, `Proposal`, `Contract`, and raw `Facts` stand on their own.

### 2. Falsify cold

Inspect the isolated unit as a hostile outsider assuming overconfidence. Report concrete flaws only:
- Excess scope (parts failing *question & strip*)
- Unstated assumptions or unverified claims
- Broken invariants, missed boundaries, or hidden shared state
- Irreversible traps and edge/stress failures

Done when concrete flaws are listed or thorough inspection finds none.

### 3. Reconcile & stop

Verify each flaw against source facts and resolve in strict precedence:
1. **Contract gap** — missing or ambiguous constraint: update `Contract` and re-run Step 2.
2. **Actionable flaw** — real error, missed boundary, or excess scope: revise `Proposal` and restart at Step 1.
3. **Trade-off** — real risk worth accepting: record its limit and revisit trigger.
4. **Noise** — false given verified facts: discard and add missing context to `Contract` if needed.

Stop when a pass finds no actionable flaws, the user accepts the risk, or 3 passes leave issues unresolved (escalate blockers instead of grinding).

Done when every finding is resolved or escalated.

## Reply shape

Keep the reply scannable in one read. End with 1–2 lines naming what was skipped or left unverified, and any open risk or trade-off.
