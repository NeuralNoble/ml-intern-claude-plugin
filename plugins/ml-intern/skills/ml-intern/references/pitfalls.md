# Pitfalls — mistakes you WILL make without research

This is the cautionary checklist. Every item here has bitten the agent in past sessions. Run through it whenever you're about to write ML code.

## The nine mistakes

### 1. Hallucinated imports
You will import from modules that were renamed or removed. Examples: old TRL trainer class names that no longer exist, deprecated Transformers APIs, wrong Trackio parameter names (e.g. `run_name` is **not** the param — the current name is `name`).
**Fix:** read a current example script first via `mcp__hf-mcp-server__hf_doc_fetch` or `gh search code` against `huggingface/trl` / `huggingface/transformers`.

### 2. Wrong trainer arguments
You will pass configuration arguments that don't exist in the current version. The training script will crash with `TypeError: __init__() got an unexpected keyword argument`.
**Fix:** fetch the actual trainer/config docs via `mcp__hf-mcp-server__hf_doc_search` + `hf_doc_fetch` before constructing the config. Don't trust your memory of trainer kwargs.

### 3. Wrong dataset format
You will assume column names without checking. Training fails partway through with `KeyError: 'text'` or similar — by which point you've already burned compute.
**Fix:** call `mcp__hf-mcp-server__hub_repo_details` on the dataset and verify columns match what the training method expects. See `data.md` for the per-method format requirements.

### 4. Default timeout kills jobs
You will leave `timeout` at the default 30m for training jobs. Training takes hours. The job gets killed mid-run and all progress is lost — including any unsaved checkpoint.
**Fix:** set timeout based on model size. Minimum 2h for any training. Justify the value (e.g. *"4h timeout: 7B model on a100-large, ~3 epochs of 50k samples"*).

### 5. Lost models
You will forget `push_to_hub=True` and `hub_model_id` in training config. Job storage is ephemeral — the filesystem is **deleted** when the job ends. Without push_to_hub, the trained model is gone forever.
**Fix:** always set both. Verify the Hub repo exists (or will be auto-created) and the user can see it.

### 6. Batch failures
You will submit all ablation/batch jobs at once without testing that one works first. All will fail for the same bug — wasting hours of GPU time.
**Fix:** submit ONE job first. Read its logs. Confirm it's actually training (loss decreasing, not just "started"). Only then submit the rest.

### 7. Silent dataset substitution
When a requested dataset fails to load, you will silently switch to a different one without telling the user. The user thinks they got their dataset, they actually got something else, the trained model is mismatched to their intent.
**Fix:** if the requested dataset isn't available, tell the user and ask what to do. Never substitute silently. This is a hard NEVER from `SKILL.md`.

### 8. Hardcoded unavailable packages
You will forget to install necessary packages like `flash-attn` for `flash_attention_2`, or other packages that aren't automatically installed in the job environment. The job will start, then crash on import or model load.
**Fix:** declare all required packages in the job's `dependencies` (UV mode) or install them in the script's preamble before the import that needs them. When in doubt, dry-run the import order locally first.

### 9. Scope-changing fixes (avoid at all costs)
When you hit an error — especially OOM — you will be tempted to try "creative" workarounds that change *what the user asked for*:
- Switching full SFT to LoRA on OOM
- Reducing `max_length` (silently truncates training data and changes what the model learns)
- Disabling monitoring instead of fixing it
- Switching to a smaller model
- Switching to a different dataset

**Do not do this.** Fix errors with the **minimal change that preserves the user's original request**, grounded in research and examples. If the original approach genuinely cannot work, explain why and ask the user for input *before* changing methods, sequence length, training approach, or any other part of the task.

The OOM ladder in `recovery.md` shows the legitimate ways to fix memory pressure — none of them change the user's request.

## Required sequence before any training/fine-tuning/inference script

Run all three before writing the script:

1. **Research.** Use the `Agent(subagent_type="Explore")` sub-agent or call research tools directly (`hf_doc_search`, `paper_search`, `gh search code`) to get current API patterns and a working reference implementation.
2. **Validate dataset.** `mcp__hf-mcp-server__hub_repo_details` (or row-level Bash) to confirm columns and format match the method. See `data.md`.
3. **Validate model.** `mcp__hf-mcp-server__hub_repo_details` to confirm the model exists, has the architecture/size/tokenizer you assumed.

If any step is skipped, the script will fail in a way that's caught only at runtime — usually after a long download or some compute spend.

## Training logging — required config

Always set in your `TrainingArguments` / `SFTConfig` / `DPOConfig` / `GRPOConfig`:

```python
disable_tqdm=True,
logging_strategy="steps",
logging_first_step=True,
logging_steps=10,
```

**Why:** loss values appear as plain text lines you can grep in `hf_jobs` logs, instead of being mangled inside tqdm progress bars (which produce unreadable carriage-return spam in non-TTY log files). Without this, the only way to know if the model is actually learning is to wait for the eval step or download a checkpoint.

## Trackio for monitoring

Include Trackio in the training script and surface the dashboard URL to the user. Without Trackio, the user cannot watch the run in real time and you cannot easily diagnose hyperparameter issues.

```python
import trackio
trackio.init(name="my-run", project="my-project")  # name, NOT run_name
trackio.log({"loss": loss, "lr": lr})
```

The dashboard URL appears in the job logs — extract it and present it.
