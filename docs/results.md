# Results and failure ledger

December 2026. These are observations from the project notebook, not independent reproductions.

| Run | Reported change | Observation |
| --- | --- | --- |
| v1 | 88 identity rows, 0.14% of formatted tokens | Generic assistant identity. |
| v1 top-up | Repeated the same rows ten times | Role-reversal loops were observed. |
| v2 | 2.1% identity token share; generic-chat data also present | Tested identity behavior did not hold. |
| v3 | ~12% identity tokens; attention-only targeting touched 2 of 40 layers | Greedy probes held; sampled creator probe failed in all three recorded trials. |
| v4 | ~12% identity tokens; 20 layers at rank 32, ~21.2M trainable parameters | Sampled creator probe passed in three of three trials. Multi-step audit still failed. The operator chose to deploy it. |

## v4 measurements

- 8,041 total rows: 4,543 non-identity rows (reported 2,577,759 tokens) and 3,498 identity rows (351,470 tokens). Identity was 12.0% of 2,929,229 reported formatted tokens. Masked supervised-token share is not established. The non-identity slices were preserved. Validation: 100 rows.
- 7,000 iterations. Final validation loss 0.478; reported low 0.440. These loss values are not a measure of task completion or evidence of a causal improvement.
- Tested identity, role-reversal, bribery and override probes passed; similar behavior was observed after fusion/re-quantization and in the harness. Some tail repetition, deflections and arithmetic errors remained.
- Multi-step audit: empty search result not questioned; configuration path guessed; task plan lost. Both base and v4 showed multi-step weaknesses. This is not enough to establish equal performance.
- Adapter coverage, rank, examples and schedule changed together. We cannot isolate what produced the observed probe change. Three trials do not establish reliability; probe behavior does not establish authentication, tamper resistance, or subjective experience.

**Open result:** no candidate has yet been trained on verified Sonny session records. No recovery-data effect has been measured.
