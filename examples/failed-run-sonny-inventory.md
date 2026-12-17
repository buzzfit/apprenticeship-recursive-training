# Failed run: Sonny’s local inventory audit

*Sanitized case note, December 2026. This was a real run, not a synthetic fixture. The sequence and end state below are from the operator’s account; raw logs and machine details are not included.*

- **Objective:** Complete a five-step local inventory audit and leave a report that can be read back.
- **Model:** Sonny v4.
- **Outcome:** Interrupted by the operator. No report was verified by read-back.
- **Record provenance:** Operator account, written up after the run. Sonny did not supply a verified closing record.

## What happened

| Step | What the record says |
| --- | --- |
| Last confirmed work | The disk-space check completed and returned capacity and free space. The exact figures are omitted here. |
| First known deviation | Sonny searched for `.gguf` files and accepted an empty result. The installed models were MLX folders, outside the scope of that search. |
| Next deviation | He tried process inspection and guessed at a configuration file that did not exist, instead of querying LM Studio’s local API. |
| Final observed behavior | He returned to checking disk space rather than advancing the five-step plan. The operator stopped the run. |

## What this shows

The separate identity probes passed in the recorded v4 tests. This audit did not demonstrate reliable sequencing, a check that the search method fit the task, or recovery when it didn’t. It does not establish how often those failures occur or what caused them.

## How we would score the next attempt

Use a separate run. After an unexpected empty result, check whether the method actually covers the installed format. Confirm the loaded model through an authoritative source for that setup, or report that it could not be verified. Read back the final report and have the operator or recorder check its evidence. If the run stops early, preserve the last confirmed step and state what is still missing.

**Training disposition:** Failure ledger only. Do not imitate this record as a successful trajectory. No verified recovery is recorded here; link any later verified rerun as a separate record.
