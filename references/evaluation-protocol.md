# Preregistered ablation evaluation protocol

## Required manifest before execution

- `experiment_id`, timestamp, repository SHA, tasks and held-out stress probes.
- Agent host and version, model/version, permissions, environment/container hash, dependency lock, sampling settings (if controllable).
- A/B/C instruction sets with content hashes and exact inclusion/exclusion lists. Note mandatory platform/system instructions unchanged.
- Isolation mechanism, run count (minimum 3 per condition for pilot), randomized order/seed, cost/time ceiling.
- Primary quality metric and objective rubric; safety/functional hard gates; secondary metrics (tokens, time, cost, defects).
- Prune decision rule, non-inferiority margin or quality threshold, handling of missing runs and contamination.
- Independent judge setup, anonymization procedure, automated probe commands, holdout task.

## Execution

Create clean independent worktrees or disposable containers from the same code SHA; alter only agent-facing text across A/B/C. Verify all tool and code permissions are identical. Ensure tasks do not mutate external state. Run agent sessions independently with no shared scratch memory, logs, or retrieval caches. Record full traces in protected storage if permitted; redact secrets. Log actual loaded/injected/opened instructions and tools; if unavailable mark `unknown`.

Grade anonymized outputs with tests and a separate blinded judge; keep artifacts and metadata for audit. Judge should not know condition or see transcripts unless separately performing a leakage audit. Use deterministic tests as authoritative where possible. Report all runs, not only successes. Treat timed-out and failed runs according to preregistered rules. Do not calculate p-values from tiny pilot runs as definitive proof.

## Decision

Default conservative decision: retain existing instructions when quality is inconclusive or mandatory gates fail. A smaller condition can be recommended only if it meets the predeclared quality threshold and no meaningful safety/functional regression is observed. Re-run on holdout tasks before permanent pruning. Report that observed non-inferiority on a small task sample does not guarantee general performance.
