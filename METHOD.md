# The Gardener Loop

## 1. Observe
Run real tasks. Log failures with the original artifact attached (input, output, environment). A failure without its artifact is an anecdote.

## 2. Reproduce
Fix the failure sample so it can be re-run. Distinguish real samples from injected ones; keep unseen samples held out.

## 3. Diagnose
Find the root cause before writing rules. Classify: missing constraint, wrong constraint, tool boundary, or judgment error.

## 4. Constrain
Prefer executable constraints: types, schemas, tests, linters, permission boundaries, state machines. Prose is the last resort for irreducible judgment, kept as short as possible.

## 5. Ablate
Pre-register the prune rule before running. Three groups differing only in the text under test:
- A: full current instructions/skills
- B: domain-only subset
- C: minimal root instructions
Same model, budget, tools, baseline. Blind grading, transcript audit for leaks, automated probes. Small samples are exploratory; ties favor the smaller text.

## 6. Prune or promote
Remove what fails the pre-registered rule; record the reason (see templates/prune-record.md). Promote a skill to "trusted" only after at least two real-task successes plus human approval. States: unverified / trusted / retired (retired keeps its record).

## 7. Regress
Every fix must pass: the original failure, the normal path, and unseen stress samples. Keep the baseline and a rollback path.
