# Ablation Plan (pre-register before running)

- Skill/text under test:
- Real tasks (1–2, representative):
- Groups: A full / B domain-only / C minimal (differ only in text)
- Replicates per group: 3 fresh isolated runs
- Same: model, budget, tools, baseline
- Scoring (100): task 30 / automated checks 30 / quality 20 / constraints 15 / efficiency 5
- Prune rule (example): drop the larger text unless its median beats the smaller by >=2 with no critical regression
- Blinding: strip group markers; audit transcripts for leaks
- Decision & evidence links:
