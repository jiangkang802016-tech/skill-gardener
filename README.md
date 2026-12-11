# Skill Gardener

**Prune agent skills with ablation evidence.**

给 Agent Skill 做验证、消融与淘汰，留下可审计的负结果。

> Status: v0.1 experimental. Method and templates, not a finished tool. Feedback welcome.

## Why

Agent skills accumulate. Instructions pile up, nobody knows which lines earn their context window, and failures repeat because nothing forces a constraint. Skill Gardener is a pruning discipline:

1. **Observe** real tasks, collect real failures.
2. **Reproduce** the failure with the original artifact.
3. **Diagnose** the root cause.
4. **Constrain** with executable checks first (types, tests, linters, gates); prose only for irreducible judgment.
5. **Ablate**: A/B/C groups that differ only in the text under test, blind grading, pre-registered prune rule.
6. **Prune or promote**: keep only what proves gain; record the reason for every removal.
7. **Regress**: original failure, normal path, unseen stress samples.

The output is not just a score. It is an auditable record of what was removed, why, and what evidence supported it — including negative results.

## What's inside

- `METHOD.md` — the gardener loop, step by step.
- `GATES.md` — seven quality gates for a skill lifecycle (inventory, evidence, promotion, production interception).
- `templates/ablation-plan.md` — pre-register an ablation before running it.
- `templates/prune-record.md` — record a removal decision with evidence.
- `templates/failure-case.md` — capture a real failure as a regression sample.

## Principles

- Empirical over plausible: prove a skill helps, or prune it.
- Executable constraints beat prose reminders.
- Negative results are deliverables.
- Promotion requires repeated real-task success plus human approval.
- No skill touches formal production while still "unverified".

## Attribution

This method was assembled and field-tested by the author from public engineering practice: verification-first agent loops, ablation evaluation, type-driven constraint design, and skill lifecycle governance. Sources that shaped it are credited in `SOURCES.md`. The synthesis, gate design, and templates are the author's own; no third-party text is reproduced.

## License

MIT
