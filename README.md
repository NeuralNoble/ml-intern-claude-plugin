# ml-intern marketplace (Claude Code)

A single-plugin Claude Code marketplace that ships **ml-intern** — an opinionated ML engineering assistant for the Hugging Face ecosystem.

The plugin ports the v3 system prompt and literature-crawl research sub-agent from [huggingface/ml-intern](https://github.com/huggingface/ml-intern) into Claude Code primitives (skill + sub-agent + recommended permissions). It activates **only** when you explicitly say *"let's do ml-intern"* / *"ml-intern mode"* — never on generic ML phrases.

## Layout

```
.
├── .claude-plugin/
│   └── marketplace.json                # marketplace catalog (lists ml-intern)
├── plugins/
│   └── ml-intern/
│       ├── .claude-plugin/
│       │   └── plugin.json             # plugin manifest
│       ├── skills/
│       │   └── ml-intern/
│       │       ├── SKILL.md
│       │       └── references/{pitfalls,jobs,data,recovery}.md
│       ├── agents/
│       │   └── ml-research.md          # literature-crawl sub-agent
│       └── settings.recommended.json   # template permissions config
├── README.md
├── LICENSE
└── .gitignore
```

## Install

### One-time per machine — register the marketplace

```bash
claude plugin marketplace add NeuralNoble/ml-intern-claude-plugin
```

This just adds the marketplace to your local Claude Code catalog. **Nothing activates yet** — no project gets the plugin until you explicitly install it below.

### Per project — install with `--scope project`

In each project where you want the ml-intern playbook:

```bash
cd /path/to/your-project
claude plugin install ml-intern@ml-intern-marketplace --scope project
```

The `--scope project` flag is what makes this opt-in: the enable-flag is written to that project's `.claude/settings.json`, so the plugin only loads when Claude Code is launched in that directory.

### One-time per project — register the HF MCP server

Hugging Face's hosted MCP server is OAuth-protected, so each project needs to run the OAuth flow once (the plugin can't auto-OAuth):

```bash
# Still in your project directory
claude mcp add hf-mcp-server -t http "https://huggingface.co/mcp?login"
```

Then start Claude Code in this directory and run `/mcp` — a browser tab opens for HF authorization. Once.

## Use

In any project where you've installed the plugin:

> *"let's do ml-intern — fine-tune Llama-3-8B on HuggingFaceH4/ultrachat_200k"*

The skill activates, loads the playbook into context, and Claude follows the literature-first workflow:

1. Spawn `ml-research` sub-agent → returns a ranked recipe table from the literature.
2. Validate dataset format against training method requirements (SFT / DPO / GRPO).
3. Validate model architecture and size.
4. Output the pre-flight checklist (reference impl, dataset verified, `push_to_hub` set, timeout justified, Trackio included).
5. Launch via `mcp__hf-mcp-server__hf_jobs` (you'll be prompted to approve via the recommended permissions).
6. Surface the Trackio dashboard URL and the Hub model URL.

If you never say the trigger phrase, the skill stays out of the way and Claude behaves normally.

### Trigger phrases (explicit-only)

The skill activates only when you mention `ml-intern` (or variants) by name:

- *"let's do ml-intern"* / *"lets do mlintern"*
- *"ml-intern mode"* / *"ml intern mode"*
- *"use ml-intern"* / *"activate ml-intern"* / *"switch to ml-intern"*
- *"/mlintern"*

Generic phrases like *"fine-tune X"*, *"run an HF job"*, *"find a dataset"* will **not** trigger it. You opt in.

## Manage

```bash
# List installed plugins
claude plugin list

# Pull marketplace updates from GitHub
claude plugin marketplace update

# Disable in current project (without uninstalling)
claude plugin disable ml-intern

# Remove from current project entirely
claude plugin uninstall ml-intern
```

## What's covered (v3 system prompt mapping)

| Original v3 section | Plugin location |
|---|---|
| Knowledge-outdated warning + 5-step workflow | `SKILL.md` |
| The 9 mistakes you'll make without research | `references/pitfalls.md` |
| Required pre-code sequence + training-logging config | `references/pitfalls.md` |
| Pre-flight checklist for `hf_jobs` | `references/jobs.md` |
| Hardware sizing matrix | `references/jobs.md` |
| Batch / ablation handling | `references/jobs.md` |
| Sandbox-first development | `references/jobs.md` |
| Autonomous-mode loop (research → train → eval → improve) | `references/jobs.md` |
| Data audit protocol | `references/data.md` |
| Dataset format requirements per method | `references/data.md` |
| Error diagnosis discipline | `references/recovery.md` |
| OOM ladder + no-scope-changing-fixes rule | `references/recovery.md` |
| Doom-loop stop rule | `references/recovery.md` |
| Task-completion checklist | `references/recovery.md` |
| Research sub-agent prompt + tool whitelist + recipe table | `agents/ml-research.md` |

## Tool mapping (original repo → Claude Code)

| Original `agent/tools/` | Claude Code equivalent |
|---|---|
| `research` (sub-agent) | `Agent(subagent_type="ml-research")` |
| `hf_papers` | `mcp__hf-mcp-server__paper_search` + `WebFetch` for citation graphs / arxiv HTML |
| `explore_hf_docs` / `fetch_hf_docs` | `mcp__hf-mcp-server__hf_doc_search` / `hf_doc_fetch` |
| `hf_inspect_dataset` | `mcp__hf-mcp-server__hub_repo_details` + `Bash(uv run --with datasets python ...)` for row-level inspection |
| `hf_jobs` | `mcp__hf-mcp-server__hf_jobs` |
| `github_*` | `Bash` with `gh search code`, `gh api`, `gh repo view` |
| `sandbox_*` | Local `Bash` / `Read` / `Write` / `Edit`; `mcp__hf-mcp-server__dynamic_space` for cloud GPU sandboxes |
| `plan_tool` | `TaskCreate` / `TaskUpdate` |

## Limitations

Two original-repo tools have no 1:1 equivalent on HF's hosted MCP. Workarounds are documented in the relevant skill files:

- **Citation-graph traversal & section-level paper reading** — HF MCP exposes only `paper_search`. The `ml-research` sub-agent falls back to `https://api.semanticscholar.org/graph/v1/paper/...` for citations and `https://arxiv.org/html/<id>` for section reading.
- **Dataset row inspection** — HF MCP's `hub_repo_details` returns metadata only. The `data.md` reference and `ml-research` agent both fall back to `Bash(uv run --with datasets python -c "...")` for sample-row inspection.

## License

MIT for the plugin scaffolding.

## Provenance

Original system prompt and research sub-agent prompt: [huggingface/ml-intern](https://github.com/huggingface/ml-intern), Apache-2.0. Adapted files: `plugins/ml-intern/skills/ml-intern/SKILL.md` + `references/*.md` (from `agent/prompts/system_prompt_v3.yaml`); `plugins/ml-intern/agents/ml-research.md` (from `agent/tools/research_tool.py:RESEARCH_SYSTEM_PROMPT`).
