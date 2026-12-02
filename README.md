# Doubt

Language models agree with proposals by default and add unnecessary complexity. **Doubt** pairs lightweight decision hygiene with an inline adversarial pass—simplifying and falsifying non-trivial plans, architecture, and claims before you commit.

## When to Use

- **Always-on posture**: Keep decisions minimal, trace their full blast radius, and question unjustified complexity.
- **High-stakes or irreversible choices**: Migrations, public APIs, security boundaries, or commitments that are costly to undo.
- **Uncertain assumptions or doubts**: Any time a plan feels overbuilt, confident, or off-track.

## The Cold Doubt Pass

Run `@doubt` (or `/doubt`) on any proposal, plan, or decision:

1. **Frame & isolate**: State a one-line `CLAIM` and `RISK`, then isolate the minimal `Proposal`, `Contract`, and raw `Facts` (stripping prior rationale).
2. **Falsify cold**: Inspect the isolated unit as a hostile outsider for excess scope, unstated assumptions, broken invariants, and failure modes.
3. **Reconcile & stop**: Resolve findings in strict precedence (`Contract gap` → `Actionable flaw` → `Trade-off` → `Noise`) across up to 3 passes, then summarize skipped checks and open risks.

### Install Doubt

```bash
npx skills add kaeruspace/skills
```
