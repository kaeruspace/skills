---
name: doubt
description: Blind adversarial review to falsify a plan or decision before committing. Use for irreversible commitments, unverified assumptions, cross-boundary dependencies, or unfamiliar domains.
---

# Doubt

Falsify a plan or decision with a blind adversarial review before committing.

## Cycle

### 1. Frame & package

Write a one-line `CLAIM` (expected outcome) and `RISK` (how it fails) to sharpen what you are betting on; clarify the decision first if it does not fit.

Package a **blind** review unit sized for one pass (decompose oversized plans first), holding only:

- **Artifact:** the plan, decision, or proposal.
- **Contract:** goals, constraints, and non-negotiables.
- **Context:** raw facts and counter-evidence (limits, prior failures, conflicting commitments).

Done when `CLAIM` and `RISK` are one line each, and the package holds only the single-pass artifact, contract, and raw context (keeping `CLAIM`, `RISK`, and rationale out).

### 2. Run blind review

Send the blind package to an isolated reviewer subagent or fresh session using this prompt verbatim:

```text
Adversarial review. Assume the author is overconfident and falsify this artifact against the contract.
Hunt for unstated assumptions, unmet constraints, missing contingencies, hidden dependencies or misaligned incentives, irreversible traps, and failures under stress or change.
Report concrete flaws only, or state that thorough inspection found none. Do not summarize or validate strengths.

Artifact:
<paste artifact>

Contract:
<paste contract>

Context (if any):
<paste raw facts and counter-evidence>
```

If unable to spawn an isolated reviewer, escalate to the user or self-review with this prompt and mark the result **degraded**.

Done when the reviewer returns a flaws-only report or confirms none were found.

### 3. Reconcile & stop

Verify every finding against source facts, then resolve in strict precedence order:

1. **Contract gap** — constraint was missing or ambiguous: update the contract and re-run Step 2.
2. **Actionable flaw** — real error or gap: revise the artifact and restart from Step 1.
3. **Trade-off** — real risk worth accepting: record it for the user.
4. **Noise** — false due to missing context: verify, discard, and add missing context to the contract if needed.

Stop when a pass finds no flaws (or only noise/trivial items), the user accepts the artifact, two cycles yield real findings with none actionable, or three cycles finish unresolved (escalate remaining issues to the user, or return to Step 1 to decompose an oversized artifact).

Done when every finding is classified, required updates are looped, and the user receives the `CLAIM`/`RISK`, review status (clean, trade-offs accepted, escalated, or degraded), and any open trade-offs or blockers.
