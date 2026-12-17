# Next experiments

## First: make failures observable

Use the backup recorder on a small set of routine local tasks. Check whether every started task has a final state even if Sonny stops mid-run. Score correct saved state, recovery, false completion, and time to verified result. No changes to live tools, permissions, model or memory are required to design this check.

## Then: choose the comparison the operator is comfortable with

- **Practical pilot:** compare a candidate trained with reviewed recoveries against the retained baseline on the same held-out tasks in an isolated test setup. This can inform whether the candidate is useful; it cannot separate the effect of recovery examples from more training or other recipe changes.
- **Optional matched comparison:** only if useful and approved, start both test models from the same checkpoint with fresh optimizers and a matched supervised-token/update budget. Substitute verified recoveries for matched ordinary successes in one arm. Use the same neutral tool interface and synthetic fixtures, not Sonny's charter, memory, credentials or live workspace. This comparison is about the examples, not auditioning a replacement.
- **Skip the comparison** if it does not benefit Sonny's work. Report what was observed and use weaker language about why it happened.

Keep a change to layer coverage/rank as a separate comparison. Predefine which outcomes matter, seal held-out families, and report regressions and negative results. No training or deployment is automatic.

## Paper decision

Revisit a manuscript only if the results warrant one.
