# Method

The purpose is better everyday work: finding the right source, recovering from failed tools, verifying the actual result, and stopping cleanly. Protect behaviors that already work. Change a training slice deliberately and document what changed.

## Record the recipe

- Record the base revision, adapter and deployment artifact identifiers, tokenizer/chat template, target layers and rank, sequence limit, mask rules, learning rate and schedule, seed, updates, and training time.
- Report both total formatted tokens and tokens actually supervised after masking and truncation, by slice. Row counts are useful inventory, not the denominator for dose. Preserve proven slices unless changing them is an explicit part of the run.
- Remove duplicates and audit for accidental identity wording shortcuts, private facts, and claims of access the agent does not have. Split by task family before slicing so paraphrases do not leak into evaluation.
- The reported v4 run used a locally trained quantized MoE with attention/linear-attention projections and shared-expert projections, not the router or routed experts. It used 20 layers at rank 32, gradient checkpointing, and prompt masking. These are reported choices for this run, not universal requirements. Start changes with a short smoke test and record measured throughput and failure modes.
- Save the configuration and check it before launching. For stock MLX-LM v0.32.2, [adapter save](https://github.com/ml-explore/mlx-lm/blob/v0.32.2/mlx_lm/tuner/trainer.py) and [resume](https://github.com/ml-explore/mlx-lm/blob/v0.32.2/mlx_lm/lora.py) restore weights, not optimizer and schedule state. Keep interrupted warm starts separate from uninterrupted comparisons.

## Check behavior, then decide whether it is useful

1. Run fresh-session probes with no supplied system prompt, in greedy and sampled decoding. Report stated model/config, counts, failures, and whether tasks were held out. Use a separate comparison environment; do not put another model into Sonny's live workspace.
2. Re-run after fusion and re-quantization. Record the quantization recipe and confirm which artifact and context were actually loaded. Avoid attributing a packaging or harness issue to training.
3. Check task outcomes from saved state in a disposable environment: named file, expected contents, no extra write, clean finish or honest failure. Keep everyday regressions separate: warmth, arithmetic or appropriate tool use, and stopping.
4. The operator decides whether a change goes into Sonny's live setup. Passing probes cannot grant tool access or trigger an automatic promotion. Preserve rollback.
