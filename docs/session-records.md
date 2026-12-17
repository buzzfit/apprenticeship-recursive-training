# Session records

Start an external task entry before work begins, using a task ID with no personal data. Keep the recorder outside the model's chat. Sonny can supply the detailed session record when available, but his report is not the verifier.

## Close the task even if the chat dies

1. At the first meaningful action, record the task family and the expected observable result. Keep minimal checkpoints of verified steps in a local, access-controlled location.
2. If Sonny finishes, read back the expected state independently. If the session stalls, crashes or compacts before it closes, the external recorder or a human reviewer marks the same task ID as interrupted, records the last confirmed step and what was left unfinished, and notes what could not be verified. Never reconstruct a missing tool result from the model's claims.
3. Preserve the original log and add provenance for any later reviewer note. An interrupted record is still part of the failure denominator, even when it cannot be used as training data.

## Admit examples only after review

- Keep raw logs outside this repository and separate from sanitized, reviewed training copies. Never publish real prompts, private data, credentials, chat exports, model artifacts, or machine paths.
- Admit verified successes and verified recoveries only. For a recovery, record the error, corrected action and read-back. Reject lucky or ambiguous outcomes and any example with unresolved provenance.
- Keep unresolved failures in the ledger, not as successful imitation examples. A corrected rerun is a new linked record. Split by task family before producing training/eval variants; never train on gate or held-out cases.
- Use the [blank template](../templates/session-record.md). In a public example, use synthetic inputs and ordinary filenames only.

See the [worked example: Sonny’s interrupted inventory audit](../examples/failed-run-sonny-inventory.md).
