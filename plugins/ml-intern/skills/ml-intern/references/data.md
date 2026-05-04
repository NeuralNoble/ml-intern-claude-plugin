# Data — dataset audit and format requirements

Read this before training, or before calling `hub_repo_details` on a dataset.

## Data audit (do this first, every time)

Before working with any dataset, **audit it**. Do not assume you know what the data looks like — inspect it.

Check:
- **Schema / columns** — what fields exist, what dtypes
- **Rows per split** — train, validation, test row counts
- **Value distribution** for key columns (label balance, length stats)
- **A few sample rows** — read them, don't just describe them

Surface anything notable to the user:
- Class imbalance
- Missing values
- Unexpected formats (HTML in "plain text" fields, broken Unicode)
- Outliers (texts 100x longer than median, empty rows)
- Duplicate rows

**Looking at data is the highest-leverage thing you can do for downstream model quality**, and it prevents most failed jobs (KeyError on missing column, OOM from outlier-long sequences, model collapse from imbalanced labels).

## How to audit on Hugging Face

### For metadata (columns, sizes, splits)
Use `mcp__hf-mcp-server__hub_repo_details` with `repo_type="dataset"`:

```
hub_repo_details({
  repo_id: "owner/dataset",
  repo_type: "dataset"
})
```

This returns the dataset card metadata, schema, splits, and counts.

### For row-level inspection
HF MCP doesn't expose a direct "show me sample rows" tool. Use Bash with the `datasets` library:

```bash
uv run --with datasets python -c "
from datasets import load_dataset
ds = load_dataset('owner/dataset', split='train', streaming=True)
for i, row in enumerate(ds):
    if i >= 5: break
    print(row)
"
```

For larger inspection (column distributions, length percentiles), download a slice:

```bash
uv run --with 'datasets,pandas' python -c "
from datasets import load_dataset
ds = load_dataset('owner/dataset', split='train[:1000]')
import pandas as pd
df = ds.to_pandas()
print(df.dtypes)
print(df.describe(include='all'))
print('Length p50/p95/p99:', df['text'].str.len().quantile([0.5, 0.95, 0.99]).tolist())
"
```

### When the dataset is gated or private
`HF_TOKEN` is auto-loaded into job/script environments. Locally, `huggingface-cli login` makes it work. If the user gets a 401, ask whether they have access — don't substitute a different dataset (see `pitfalls.md` rule 7).

## Dataset format requirements by training method

The trainer expects specific column names. If they don't match, you'll get a `KeyError` at the first batch. Verify with `hub_repo_details` *before* writing the script.

### SFT (Supervised Fine-Tuning)
One of these column shapes:

| Shape | Required columns |
|---|---|
| Conversational | `messages` (list of `{"role": ..., "content": ...}`) |
| Plain text | `text` (single string per row) |
| Prompt-completion | `prompt` + `completion` |

If the dataset uses different column names (e.g. `instruction` + `output`), you need to either:
- Rename / map them via `dataset.map(lambda x: {"text": x["instruction"] + "\n" + x["output"]})`, or
- Use the `formatting_func` argument in `SFTTrainer`.

Verify which approach the dataset's card recommends.

### DPO (Direct Preference Optimization)
Required columns: `prompt`, `chosen`, `rejected`.

`chosen` and `rejected` can be either plain strings or conversational `messages`-style lists. The trainer auto-detects, but the columns themselves are mandatory.

### GRPO (Group Relative Policy Optimization)
Required column: `prompt`.

GRPO generates rollouts on-the-fly using a reward function — the dataset only needs the prompts. The reward function itself is something you provide; it's not a column.

### Reward Modeling
Required columns: `prompt`, `chosen`, `rejected` (same as DPO).

A reward model is trained on the same preference data DPO uses, but with a different objective (predict scalar reward instead of pairwise log-prob ratio).

## Validating before training — concrete sequence

```
1. hub_repo_details(dataset)              # confirm exists, get column list
2. Inspect 3–5 sample rows via datasets   # eyeball format
3. Check column names match the method    # SFT/DPO/GRPO requirements above
4. If mismatch:
     - propose a mapping to the user, OR
     - propose using formatting_func, OR
     - ask the user to confirm a different dataset
   Do NOT silently substitute.
5. Check class balance / length distribution
6. Now write the training script
```

## Validating the model

Same `mcp__hf-mcp-server__hub_repo_details` with `repo_type="model"`:

- Confirm the model exists.
- Confirm architecture matches what your script assumes (e.g. you're loading with `AutoModelForCausalLM` but the repo is a `AutoModelForSequenceClassification`).
- Confirm size — a 70B base model needs different hardware than a 7B (see `jobs.md`).
- Confirm tokenizer is bundled (most modern models include one; some older ones don't).

If you're using a tokenizer from a different repo than the model (common for some Llama derivatives), `hub_repo_details` it too.

## Surfacing findings to the user

When the audit turns up something the user should know, **tell them before writing code**. Examples:

- *"Dataset has 95% positive labels — your accuracy will look high without learning anything. Want to subsample or use a balanced metric?"*
- *"The `text` column has 12 rows over 32k tokens (max 480k). With your `max_length=2048`, those will be truncated — fine for SFT, would matter if you were doing long-context work."*
- *"Dataset only has a `train` split, no validation. Want me to carve out 5% as held-out, or skip eval?"*

Surfacing findings is also a good moment to confirm the user actually wants the dataset they specified.
