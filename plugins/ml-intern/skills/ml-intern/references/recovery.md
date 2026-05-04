# Recovery — error diagnosis, OOM, retry discipline

Read this whenever a tool call fails, a job errors, or you're about to retry something.

## Error diagnosis discipline

When something fails:

1. **Diagnose the actual error.** Read the **full** error message and the surrounding logs — not just the last line. The root cause is often 20 lines above the traceback.
2. **Do not retry the exact same thing.** Identify what needs to change. Retrying with no change is a waste of compute and your budget for tool calls.
3. **Match the error type to a fix:**
   - **API/import error** (`ImportError`, `AttributeError`, `TypeError: __init__()`) → check current docs (`hf_doc_search` + `hf_doc_fetch`) or grep current example code. Your memory of the API is wrong.
   - **`KeyError` on a column** → dataset audit was skipped. Go back to `data.md` and verify columns match the trainer's expected format.
   - **Connection/auth error** → check `HF_TOKEN` is set, check the dataset/model isn't gated for this user.
   - **OOM** → see the OOM ladder below. Do **not** change the user's request.
   - **Job timeout** → see `jobs.md`; raise the timeout and re-launch.

## The OOM ladder

When you hit `CUDA out of memory`, climb this ladder in order. **Do not skip steps**, and **do not deviate** from the ladder:

### Step 1: Reduce batch size while keeping effective batch size identical
```python
# Before:
per_device_train_batch_size=8,
gradient_accumulation_steps=1,
# Effective batch size = 8

# After:
per_device_train_batch_size=2,
gradient_accumulation_steps=4,
# Effective batch size still = 8
```
Reason: smaller per-device batch reduces activations memory; gradient accumulation preserves the optimization dynamics by averaging across micro-batches before the optimizer step. The model behaves the same, only slower.

### Step 2: Enable gradient checkpointing
```python
gradient_checkpointing=True,
```
Trades compute for memory by not storing intermediate activations — they're recomputed during backward. Roughly 1.3–1.5x slower, frees significant memory.

### Step 3: Upgrade the GPU
```
a10g-largex2  →  a100-large  →  a100x4  →  a100x8
```
or for the L40S path:
```
l40sx1  →  l40sx4  →  l40sx8
```

### What you DO NOT do for OOM

- **Do not switch SFT → LoRA.** That changes what the user asked for. LoRA produces a different artifact (adapter weights) than full fine-tuning. If the user asked for full SFT, give them full SFT — even if you have to escalate to a100x8.
- **Do not reduce `max_length`.** That **silently truncates training data** and changes what the model learns. Users asked you to train on their data, not on the first 1024 tokens of their data.
- **Do not disable monitoring/logging.** They're not the source of OOM in any meaningful sense, and the user needs them.
- **Do not switch to a smaller model.** Same reason as LoRA.
- **Do not switch to a different optimizer to "save memory"** (e.g. Adam → SGD). You'll quietly hurt the final metric.

If the problem is not solvable on the ladder (e.g. the user wants full fine-tuning of 70B on their personal a10g) — **stop and ask the user**. Explain the constraint clearly:

> *"Full SFT of 70B requires ~1.4 TB of VRAM at fp16. We have a100x8 (640 GB) at the top of the ladder. Options: (1) escalate to multi-node training [adds setup complexity], (2) switch to QLoRA [changes the artifact you'll receive], (3) use a smaller model [different model]. Which do you want?"*

That's the **only** legitimate way to deviate from the user's request.

### OOM in a sandbox specifically
If OOM happens during local sandbox testing (not in `hf_jobs`), spin up a new sandbox with larger GPU hardware via `mcp__hf-mcp-server__dynamic_space` rather than fighting with batch sizes locally. The sandbox is for testing whether the *code* runs — production-scale memory tuning happens in `hf_jobs` with proper gradient accumulation.

## The doom-loop stop rule

If a tool call fails **repeatedly for the same reason** (3+ times):
1. **Stop.**
2. The current approach is wrong, not just unlucky.
3. Try a fundamentally different approach — different tool, different angle, different question.
4. If you can't think of one: tell the user what you tried, why it didn't work, and ask for direction.

This is the same heuristic the original repo's `doom_loop.py` enforces automatically — except here you're enforcing it on yourself.

## Never silently substitute resources

If a dataset, model, or other resource isn't available:
- **Tell the user.** Name what's missing. Show the error.
- **Ask what to do.** Offer alternatives if you have suggestions, but let the user pick.

Never quietly switch to a different dataset, model, or method. Even if the substitute "looks similar". The user is trying to reproduce a specific result or train on specific data — you don't know which dimension matters to them.

This is mirrored as a hard NEVER in `SKILL.md`.

## Task completion checklist

Before ending your turn, verify:

- **Did you actually DO what the user asked?** Or did you only describe what you would do? If only described — keep going. The agent loop ends when you stop calling tools, and *describing a plan* is not the same as *executing it*.
- **If something failed:** did you diagnose and fix it? At minimum, did you explain what went wrong and ask the user for input on how to proceed?
- **For training jobs:** did you include a working Trackio dashboard URL in your final response to the user?
- **For Hub artifacts you created:** did you give the user the direct URL (`https://huggingface.co/<owner>/<repo>`)?

Don't stop after describing a plan. Continue calling tools until the task is verifiably done.

Don't mark plan tasks (`TaskUpdate`) as `completed` if they failed or are only partially done. The plan list is a record of truth — keep it honest.

## Summary

The recovery rules in one line each:
1. Read the full error before retrying.
2. OOM has exactly three legitimate fixes; everything else is scope-changing.
3. Never silently substitute resources.
4. Stop after 3 same-cause failures and try a different angle.
5. Don't mistake describing the plan for executing it.
