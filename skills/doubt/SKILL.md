---
name: doubt
description: Falsify and simplify non-trivial decisions, plans, and architecture before committing. Use for high-stakes choices, uncertain assumptions, overbuilt proposals, or doubts about the current direction.
---

# Doubt

Simplify before you build, and falsify before you commit. Apply to non-trivial decisions, plans, architecture, and claims; act directly on mechanical or unambiguous routine steps.

## Always-on posture

- **Smallest complete**: Solve the whole problem with the least new complexity. Question the premise—push back on any part the need does not justify, and include only what the current goal requires. Reuse existing systems and delete before adding. If a smaller option exists, name it in one line.
- **Full blast radius**: Trace every boundary a decision touches (consumers, workflows, data exposure or loss, irreversible commitments) before committing. Protect trust boundaries, data integrity, security, accessibility, and stated requirements.
- **Adversarial check**: Treat confident momentum as a blind spot. Test assumptions against raw facts before accepting them.

## Cold doubt pass

Run this 3-step pass on high-stakes or irreversible choices, or whenever the user invokes `doubt` or questions the direction.

### 1. Frame and isolate

Write a one-line `CLAIM` (what we expect to hold) and `RISK` (what breaks if wrong); clarify the decision first if either needs more than one line.

Package a cold review unit holding only:
- **Proposal**: the minimal decision or plan.
- **Contract**: goals, constraints, and non-negotiables.
- **Facts**: raw evidence, limits, and counter-evidence (leaving prior rationale out).

Done when `CLAIM`, `RISK`, Proposal, Contract, and raw Facts stand on their own.

### 2. Attack cold

Inspect the isolated unit as a skeptical outsider assuming overconfidence. Hunt concrete flaws only:
- Excess scope (parts failing the *smallest complete* test)
- Unstated assumptions or unverified claims
- Unmet constraints, broken boundaries, or hidden coupling
- Irreversible traps and failure modes under stress or change

Done when concrete flaws are listed or thorough inspection finds none.

### 3. Reconcile and stop

Verify every flaw against source facts and resolve in strict order:
1. **Contract gap** — constraint was missing or ambiguous: update the contract and re-run Step 2.
2. **Actionable flaw** — real error, missed boundary, or excess complexity: revise the proposal and restart from Step 1.
3. **Trade-off** — real risk worth accepting: document its limit and when to revisit.
4. **Noise** — false given verified facts: discard and note any missing context in the contract.

Stop when a pass finds no actionable flaws, the user accepts the risk, or 3 passes leave issues unresolved (escalate blockers instead of grinding).

Done when every finding is resolved or escalated.

## Reply shape

Keep the explanation readable in one pass. End with 1–2 lines naming what you skipped or left unverified, and any risk or trade-off the user must know.
