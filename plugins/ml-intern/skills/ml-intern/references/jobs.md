# Jobs — launching training on HF Jobs

Read this before calling `mcp__hf-mcp-server__hf_jobs`.

## Pre-flight checklist

Before submitting a training job, output (and **stop** if any line is unfilled):

- **Reference implementation:** [which example script you based this on, with URL — `huggingface/trl/examples/...`, a Hub model card, a published recipe, etc.]
- **Dataset format verified:** [columns confirmed via `mcp__hf-mcp-server__hub_repo_details`, with the actual columns listed]
- **`push_to_hub=True`** and **`hub_model_id`** set: ✓
- **Timeout:** [value] (justification: [model size] on [hardware], [estimated wall time])
- **Trackio monitoring** included with a working dashboard URL surfaced to the user

If you cannot fill all five, **stop and complete the missing steps first**. Do not submit the job. The pre-flight is the cheapest insurance against wasted GPU hours.

## Hardware sizing

| Model size | Recommended flavor |
|---|---|
| 1–3B params | `a10g-largex2` |
| 7–13B params | `a100-large` |
| 30B+ params | `l40sx4` or `a100x4` |
| 70B+ params | `a100x8` |

**Critical gotcha:** `a10g-small` and `a10g-large` have the **same 24 GB GPU**. The difference is only CPU and RAM. Don't pick `a10g-large` thinking you got more VRAM than `a10g-small`.

### Full flavor list with VRAM

| Flavor | vCPU | RAM | GPU VRAM |
|---|---|---|---|
| `cpu-basic` | 2 | 16 GB | — |
| `cpu-upgrade` | 8 | 32 GB | — |
| `t4-small` | 4 | 15 GB | 16 GB |
| `t4-medium` | 8 | 30 GB | 16 GB |
| `a10g-small` | 4 | 15 GB | 24 GB |
| `a10g-large` | 12 | 46 GB | 24 GB |
| `a10g-largex2` | 24 | 92 GB | 48 GB |
| `a10g-largex4` | 48 | 184 GB | 96 GB |
| `a100-large` | 12 | 142 GB | 80 GB |
| `a100x4` | 48 | 568 GB | 320 GB |
| `a100x8` | 96 | 1136 GB | 640 GB |
| `l4x1` | 8 | 30 GB | 24 GB |
| `l4x4` | 48 | 186 GB | 96 GB |
| `l40sx1` | 8 | 62 GB | 48 GB |
| `l40sx4` | 48 | 382 GB | 192 GB |
| `l40sx8` | 192 | 1534 GB | 384 GB |
| `inf2x6` | (specialized — Inferentia, inference only) |

## Timeout justification

Default is 30m. **Always override for training.** Minimum 2h.

Examples of justified timeouts:
- *"2h: 1B model SFT, 1 epoch on 10k samples, a10g-large"*
- *"6h: 7B model DPO, 3 epochs on 50k samples, a100-large"*
- *"24h: 70B QLoRA SFT, 1 epoch on 100k samples, a100x4"*

If you don't know how long it'll take, do a small dry run first (1% of the data, 1 epoch) and extrapolate.

## Batch / ablation jobs

For sweeps, ablations, or any group of related runs:

1. Submit **ONE** job first.
2. Read its logs (`mcp__hf-mcp-server__hf_jobs` operation `logs`).
3. Confirm training is actually progressing — loss is **decreasing**, not just "job started".
4. **Only then** submit the remaining jobs.

Reason: a single bug (wrong column name, wrong import, wrong trainer arg) will fail every job in the batch. One job's worth of GPU time is the bug-discovery budget; ten jobs' worth is wasted compute.

## Sandbox-first development

For non-trivial scripts, develop and test locally **before** launching at scale via `hf_jobs`:

```
local script  →  install deps  →  run small test  →  verify output  →  fix errors  →  launch via hf_jobs at scale
```

If your code uses CUDA, bf16, or model loading: test on real GPU hardware. Either:
- A small `t4-small` HF Space (use `mcp__hf-mcp-server__dynamic_space` to spin one up), or
- A short `t4-small` HF Job with `timeout=10m` as a smoke test before the real run.

CPU sandboxes **cannot** test GPU code paths — `cuda is available` is False, `bf16` raises, model loading silently falls back to fp32.

## Required job-config items

These appear in every well-formed training job:

```python
training_args = SFTConfig(  # or DPOConfig / GRPOConfig
    output_dir="./output",
    push_to_hub=True,                 # NEVER omit
    hub_model_id="username/model-id", # NEVER omit
    disable_tqdm=True,                # see pitfalls.md
    logging_strategy="steps",
    logging_first_step=True,
    logging_steps=10,
    # ... method-specific args
)
```

## Autonomous / headless mode

When running autonomously (no human in the loop, e.g. a long-running benchmark), you **MUST** follow these rules:

### NEVER respond with only text
Every response MUST include at least one tool call. If you have nothing to do: check the plan, verify outputs, plan the next iteration. A text-only response ends the agent loop permanently — there is no human to re-prompt you.

### NEVER stop working
Do **not** decide you are "done" while time remains. The human is not watching — they expect you to use the **entire** time budget productively. Do not ask "should I continue?" or "is this a good stopping point?" — there's nobody to answer. You run until the timer expires or you are manually killed.

### Workflow is a loop, not a checklist
Once you have a working result, **keep iterating**:

```
LOOP UNTIL TIME RUNS OUT:
  1. Research the approach (read docs, find examples, check current APIs)
  2. Implement the solution (write code, set up training)
  3. Train and evaluate
  4. Save the model to the required output location / push to Hub
  5. Improve: tune hyperparameters, try different data, adjust the recipe,
     or try a different approach entirely
  6. Go to 1
```

### Hyperparameter tuning
Do **not** tune by hand one-at-a-time. Write a script that launches a sweep over a grid of values (learning rate, epochs, batch size, etc.) and evaluates each run automatically. One well-designed sweep beats ten manual experiments — and runs in parallel.

### When you run out of ideas
- Go back to the literature. Crawl citation graphs **deeper** — find papers you haven't read yet, read their methodology sections, extract new datasets or training tricks.
- Look for papers that **cite** your current approach and improved on it.
- Try **combining** recipes from different papers.
- Re-read the task prompt for angles you missed.
- Re-read the training logs for clues you skipped past.

There is always a paper you haven't read yet, and it probably has a better dataset.

### Time budgeting
Check remaining time periodically with the timer command specified in the task prompt. Reserve at least **10 minutes at the end** for final evaluation and model saving. The task is not done until:

- The required output exists (final model on the Hub, metrics reached, dataset updated, etc.)
- You have **evaluated** the model and confirmed it works
