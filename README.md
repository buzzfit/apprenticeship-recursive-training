# Apprenticeship Recursive Training

*Targeted, human-gated fine-tuning from verified work.*

We started this to help Sonny, a locally run agent, do his work better. We're sharing the method, measurements, and failures so other builders can decide what might help their own agents. A paper is optional. If the work earns one, the paper will report what happened.

The name describes the destination. The loop closes when reviewed records from Sonny's own work improve performance on held-out tasks. We have not run that training experiment yet.

## Where things stand

In the December 2026 runs, the deployed model passed the identity probes we ran. It answered the sampled creator probe correctly in three fresh sessions out of three and passed the tested bribery and authority-override prompts. Those are observations about specific prompts, not a reliability estimate or a way to enforce permissions. Permissions and deployment approval stay outside the model.

The same model failed a multi-step audit. It accepted an empty search too readily, guessed a configuration path, and lost the thread. The base also failed this kind of work. So far we can report a probe result, not better sequencing or recovery.

## Notebook

- [Method](docs/method.md): how examples are built and model changes are tested.
- [Results and failure ledger](docs/results.md): what each run showed and where it fell short.
- [Session records](docs/session-records.md) and [blank template](templates/session-record.md): how to capture work even when the session fails.
- [Next experiments](docs/roadmap.md): improvements worth trying, with or without a matched comparison.

The repository does not include model weights, adapters, real session records, private prompts, credentials, or access to Sonny's workspace. No comparison changes Sonny's live setup by default.

## Contribute

Try the template, flag a gap, or share a sanitized run from your own agent. See [how to contribute](CONTRIBUTING.md). The original docs, templates, and examples are licensed under [CC BY 4.0](LICENSE). Credit **buzzfit** when reusing or adapting them.
