# Inventory and claim schema

Inventory CSV/Markdown columns: `path`, `bytes`, `estimated_tokens`, `estimator`, `agent_target`, `loading_mechanism`, `scope`, `precedence`, `exposure_observed`, `references`, `notes`.

Claim ledger: `claim_id`, `path:line`, `paraphrased_claim`, `primary_class`, `secondary_classes`, `confidence`, `source_of_truth`, `enforcement_candidate`, `risk_if_removed`, `recommended_action`, `validation`.

Decision checks:
- Redundant: same semantics and scope already enforced or readily discoverable? If not, do not classify as safely removable.
- Enforceable: can a deterministic checker detect a violation with manageable false positives? If not, keep judgment.
- Knowledge: does it explain why, external contract, domain invariant, or risk not derivable from code? Preserve pending broader evaluation.
- Duplicate: is precedence known, and would consolidating change instructions available in a subdirectory?
- Uncertain: avoid pretending inferred historical intent is fact.

Estimate tokens with host tokenizer if available; otherwise report a rough estimate explicitly labeled. Count actual bytes using filesystem metadata, not rendered Markdown length. Exclude generated/vendor content unless explicitly targeted. Avoid dumping sensitive documents into external judge prompts.
