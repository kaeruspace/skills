# Doubt

Language models agree with proposals by default and add unnecessary complexity. **Doubt** pairs lightweight decision hygiene with an inline adversarial pass—simplifying and falsifying non-trivial plans, architecture, and claims before you commit.

## When to Use

- **Always-on posture**: Keep decisions minimal, trace their full blast radius, and question unjustified complexity.
- **High-stakes or irreversible choices**: Migrations, public APIs, security boundaries, or commitments that are costly to undo.
- **Uncertain assumptions or doubts**: Any time a plan feels overbuilt, confident, or off-track.

## The Cold Doubt Pass

Run `@doubt` (or `/doubt`) on any proposal, plan, or decision:

1. **Frame and isolate**: State a one-line `CLAIM` and `RISK`, then separate the minimal `Proposal`, `Contract`, and raw `Facts` (without prior rationale).
2. **Attack cold**: Inspect the isolated unit as a skeptical outsider for excess scope, unstated assumptions, boundary breaks, and failure modes.
3. **Reconcile and stop**: Classify findings strictly (`Contract gap` → `Actionable flaw` → `Trade-off` → `Noise`) across up to 3 bounded passes, then summarize skipped checks and open risks.

### Install Doubt

```bash
npx skills add kaeruspace/skills
```
