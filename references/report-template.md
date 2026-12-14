# Report template

## Scope and status
Mode; repo/ref; target agents; inspected vs excluded files; permissions; limitations.

## Inventory summary
Files, total bytes, estimated tokens, by loading mechanism; actual exposure evidence.

## Claim ledger
`path:line | claim | class | confidence | source of truth | action | verification`.

## Executable enforcement proposals / changes
For each: rule, tool, scope, exceptions, negative test, current state (`proposed`, `implemented`, `verified`, `CI-enforced`).

## Experiment preregistration
Frozen tasks, A/B/C text sets and hashes, replicates, environment controls, budget, quality rubric, prune threshold.

## Results
`condition | run | task | test score | blinded quality | safety gate | tokens | time | cost | exposure | notes`.
Summarize median, dispersion, failures, contamination, missing data, and limitations. Mark `not run` if no actual experiment.

## Decisions
Retain/convert/consolidate/prune/inconclusive for each candidate, with explicit evidence and residual risk.

## Change and rollback log
Exact files edited, commands and outcomes, reversible patch location, validation, owners/approvals needed, follow-up eval.
