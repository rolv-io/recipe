<p align="center">
  <a href="https://rolv.io">
    <img src="assets/logo.svg" width="400" height="400" alt="Rolv Logo" />
  </a>
</p>
<h1 align="center">Rolv Recipe Specification & Authoring Guide</h1>
<p align="center">
  <strong>Self-contained, reproducible, agent-ready analytical workflows for life sciences & computational biology.</strong>
</p>

<p align="center">
  <a href="https://rolv.io"><img src="https://img.shields.io/badge/platform-Rolv_Agentic-emerald?style=flat-square&logo=electron" alt="Platform" /></a>
  <a href="https://github.com/rolv-io/recipe/tree/main/examples"><img src="https://img.shields.io/badge/examples-browse_blueprints-blue?style=flat-square&logo=github" alt="Examples" /></a>
  <img src="https://img.shields.io/badge/runtimes-R_•_Python_•_Bash-purple?style=flat-square" alt="Runtimes" />
  <img src="https://img.shields.io/badge/protocol-MCP_Ready-teal?style=flat-square" alt="MCP Ready" />
  <img src="https://img.shields.io/badge/reproducibility-process--isolated-orange?style=flat-square" alt="Reproducibility" />
</p>

---

> [!NOTE]
> A **Recipe** is a versioned, portable scientific workflow package. It encapsulates DAG topology (including conditional branching, bounded loops, and human checkpoints), isolated scripts, environment manifests, smoke tests, and operational troubleshooting knowledge.

<p align="center">
  👉 <strong><a href="https://github.com/rolv-io/recipe/tree/main/examples">Explore example recipes in the repository →</a></strong>
</p>

---

### 🧬 The Anatomy of a Recipe
```mermaid
flowchart LR
    A["📄 recipe.md\n(Metadata & Docs)"] --> E["📦 Portable Recipe Package"]
    B["🗺️ workflow.json\n(DAG, Decisions & Checkpoints)"] --> E
    C["🔒 env/\n(Dependency Manifests)"] --> E
    D["💻 template_code/\n(Isolated Scripts)"] --> E
    T["🧪 test_setup & troubleshooting.md\n(Smoke Tests & Fixes)"] --> E
    E --> F["🚀 Reproducible Execution\n(Rolv Desktop & rolv-mcp)"]

    style E fill:#0f172a,stroke:#10b981,stroke-width:2px,color:#fff
    style F fill:#1e293b,stroke:#3b82f6,stroke-width:2px,color:#fff
```

# Rolv Recipe Specification & Authoring Guide

A **Recipe** is a self-contained, versioned, and reproducible scientific analysis workflow package. It encapsulates data flow, execution scripts, agentic research/decision steps, environment manifests, smoke tests, documentation, and troubleshooting knowledge.

Recipes execute identically on the visual canvas in **Rolv Desktop** and headlessly through **`rolv-mcp`** (so external AI coding agents can search, inspect, validate, patch, and run Rolv recipes), and are indexed in Rolv's local and cloud knowledge bases.

An example recipe is available at: https://github.com/rolv-io/recipe/tree/main/examples

---

## 1. Recipe Package Structure (File Tree)

To author a recipe outside of Rolv (e.g., in an editor, git repository, or via `rolv-mcp`), create a directory with the following structure:

```
my-recipe/
├── recipe.md                  # [Required] YAML frontmatter + human documentation
├── workflow.json              # [Required] DAG definition (nodes, edges, contracts, policies)
├── troubleshooting.md         # [Optional] Recorded error/fix history
├── test_setup.R               # [Recommended] Smoke-test data generator (.R, .py, or .sh)
├── env/                       # [Recommended] Runtime dependency manifests
│   ├── python-requirements.txt
│   ├── r-packages.txt
│   └── system-tools.txt
├── template_code/             # [Required for compute] Standalone executable scripts
│   ├── step1_qc.R
│   └── step2_deseq.R
├── source/                    # [Optional] Bundled helper libraries/source files
└── test_data/                 # [Optional] Small static test fixtures
```

---

## 2. File Specifications

### 2.1 `recipe.md` (Required)

Defines identity metadata via YAML frontmatter and provides end-user documentation.

```markdown
---
id: bulk-rnaseq-analysis
name: Bulk RNA-seq Analysis
version: 1
type: user
r_version: "4.4.1"
---

# Bulk RNA-seq Analysis

## What this recipe does
Performs quality control, size-factor normalization, and differential expression analysis comparing control and treated conditions using DESeq2, followed by automated literature synthesis of top up-regulated marker genes.

## Steps
1. Data Ingestion
   Reads raw count matrix, sample condition metadata, and optional adjusted p-value cutoff.
2. Normalization & QC
   Loads raw counts and metadata with DESeq2, filters low-count genes, estimates size factors, and saves normalized_counts.rds.
   Code: `template_code/step1_qc.R`
3. Differential Expression
   Fits a DESeq2 negative binomial GLM, applies FDR correction, and exports de_results.csv and volcano_plot.png.
   Code: `template_code/step2_deseq.R`
4. Marker Gene Research
   Searches PubMed for top up-regulated genes and summarizes associated pathways.
5. Artifact Ledger
   Compiles output tables, figures, and markdown reports.

## Environment
Dependencies are listed in:
- `env/python-requirements.txt`
- `env/r-packages.txt` (R 4.4.1)
- `env/system-tools.txt`

## Notes
Review steps, code, and dependencies as needed.
```

#### Schema Reference
* **Required frontmatter fields**:
  * `id`: Unique lowercase slug with hyphens (e.g., `bulk-rnaseq-analysis`).
  * `name`: Human-readable title of the recipe.
  * `version`: Positive integer revision (`1`, `2`, ...). Synchronized automatically upon Cloud Library publish.
  * `type`: Recipe origin — one of `user`, `team`, or `validated`.
* **Optional frontmatter fields**:
  * `python_version` / `r_version`: Runtime version pins (e.g., `"3.12"`, `">=3.11"`, `"4.4.1"`).
  * `cloud_id`: System-managed identifier added automatically on cloud-linked folder exports so re-importing preserves cloud identity and submits updates rather than duplicates.
  * `description` / `tags`: Optional summary and keyword tags.
* **Sections in Order**:
  1. `# <Recipe Name>`: Top-level title matching `name`.
  2. `## What this recipe does`: Scientific overview and methodological summary.
  3. `## Steps`: Topologically sorted list (`1. <Node Label>`), with indented description and `Code: \`template_code/<path>\`` for script nodes.
  4. `## Environment`: Bulleted list referencing `env/` manifests.
  5. `## Notes`: Operational guidance, constraints, or author review notes.
* **Preserving docs on code edits**: When patching node scripts (e.g., via `patch_recipe_node`), preserve `recipe.md` frontmatter and prose verbatim and use **Sync Docs** in Rolv Desktop to refresh documentation from diffs.

---

### 2.2 `workflow.json` (Required)

Defines the workflow graph, node contracts, checkpoints, decision/loop logic, and auto-healing policies.

```json
{
  "id": "bulk-rnaseq-analysis",
  "nodes": [
    {
      "id": "data_input",
      "name": "Data Ingestion",
      "description": "User-supplied counts table, sample metadata, and optional FDR threshold.",
      "kind": "manual",
      "node_type": "data_input",
      "expects": [],
      "produces": ["count_matrix", "metadata"],
      "bindings": {
        "COUNTS_CSV": {
          "value": "",
          "description": "Raw gene count matrix (CSV/TSV)"
        },
        "METADATA_CSV": {
          "value": "",
          "description": "Sample condition metadata table (CSV/TSV)"
        },
        "PADJ_CUTOFF": {
          "value": "0.05",
          "description": "Adjusted p-value significance cutoff (default: 0.05)",
          "optional": true
        }
      }
    },
    {
      "id": "step_1",
      "name": "Normalization & QC",
      "description": "Load the raw gene count matrix and sample metadata from input.json using DESeq2, filter low-count genes across replicates, estimate size factors, and write normalized_counts.rds for downstream modeling.",
      "kind": "script",
      "node_type": "compute",
      "language": "r",
      "path": "template_code/step1_qc.R",
      "expects": ["COUNTS_CSV", "METADATA_CSV"],
      "produces": ["normalized_counts.rds"],
      "troubleshooting_policy": "normal",
      "self_correct": true,
      "max_retries": 3
    },
    {
      "id": "step_2",
      "name": "Differential Expression",
      "description": "Fit a DESeq2 negative binomial generalized linear model from normalized_counts.rds using sample condition metadata, apply Benjamini-Hochberg FDR adjustment, and save de_results.csv plus volcano_plot.png.",
      "kind": "script",
      "node_type": "compute",
      "language": "r",
      "path": "template_code/step2_deseq.R",
      "expects": ["normalized_counts.rds", "PADJ_CUTOFF"],
      "produces": ["de_results.csv", "volcano_plot.png"],
      "is_core": true,
      "troubleshooting_policy": "touch_last",
      "troubleshooting_reason": "Core contrast formulas must remain preserved",
      "self_correct": true,
      "max_retries": 2,
      "checkpoint": {
        "when": "after",
        "prompt": "Review volcano_plot.png and de_results.csv before running literature research."
      }
    },
    {
      "id": "step_3",
      "name": "Marker Gene Research",
      "description": "Searches PubMed for top up-regulated genes and synthesizes pathway context.",
      "kind": "agent",
      "node_type": "research",
      "language": "agent",
      "research_mode": "full",
      "instructions": "Read de_results.csv, search PubMed for the top 5 up-regulated genes, and summarize associated pathways with PMIDs.",
      "structured_output": true,
      "structured_fields": "gene_symbol, p_val, log2fc, pubmed_summary",
      "expects": ["de_results.csv"],
      "produces": ["literature_report.md"]
    },
    {
      "id": "data_output",
      "name": "Artifact Ledger",
      "description": "Terminal ledger tracking all produced tables, figures, and reports.",
      "kind": "manual",
      "node_type": "data_output",
      "expects": ["volcano_plot.png", "literature_report.md"],
      "produces": []
    }
  ],
  "edges": [
    { "from": "data_input", "to": "step_1" },
    { "from": "step_1", "to": "step_2" },
    { "from": "step_2", "to": "step_3" },
    { "from": "step_3", "to": "data_output" }
  ]
}
```

#### Node Types

| `node_type` | `kind` | Purpose |
|---|---|---|
| `data_input` | `manual` | Declares pipeline input slots (`bindings`) and optional `test_setup` script. Required whenever any script reads `input.json`. Must not have incoming edges. |
| `compute` | `script` | Isolated `"r"`, `"python"`, or `"bash"` script under `template_code/`. |
| `research` | `agent` | LLM-driven analysis/literature node (`research_mode`: `"interpret"`, `"literature"`, or `"full"`). |
| `decision` | `agent` | 2-branch conditional router and bounded loop controller (`mode`: `"ai"` or `"rule"`). |
| `recipe` | `recipe` | Local composite node that runs another recipe in an isolated `runs/<node_id>/` subfolder. |
| `data_output` | `manual` | Terminal artifact ledger collecting outputs from the run. |

#### Node & Edge Field Reference
* **`id` / `name` / `description`**:
  * Every compute/script node **must** have a retrieval-grade `description` (**≥ 60 characters and ≥ 10 words**, not repeating the node `name` or `id`) summarizing what it computes, key libraries/tools/methods, and inputs/outputs. Enforced by `validate_recipe`, `save_recipe`, and `patch_recipe_node`. Research, decision, recipe, and I/O nodes are exempt.
* **`path` & `language`** *(compute nodes)*:
  * `path` must stay inside `template_code/` (no `..` path traversal) and exist on disk.
  * `language` is `"r"`, `"python"`, or `"bash"`.
* **`bindings`** *(`data_input` only)*:
  * Object mapping input keys to `{ "value": "<default or empty>", "description": "<what this input is>", "optional": true }`.
  * Omit `"optional"` (or set `false`) for required inputs. Leave file paths as `""` (never hardcode personal absolute paths); scalar defaults such as `"0.05"` or `"10"` may be kept.
  * Optional `test_setup` and `test_setup_language` (`"r"` | `"python"` | `"bash"`) may also be placed directly on the `data_input` node.
* **`expects` & `produces`**:
  * Artifact/key labels used for clarity and by Rolv's **Mid-Workflow Entry Matching** engine (`findEntryPoint`) to skip completed upstream steps when intermediate files are already available.
* **`troubleshooting_policy` / `is_core` / `self_correct` / `max_retries`**:
  * `"normal"`: Standard AI auto-healing.
  * `"touch_last"` (with `is_core: true` and optional `troubleshooting_reason`): Protected golden node. Auto-healing fixes upstream adapters first, and `patch_recipe_node` refuses edits unless `force: true` is explicitly passed.
  * `self_correct` (`boolean`) and `max_retries` (`1`–`20`) control per-node automatic retry behavior.
* **`checkpoint`** *(optional on compute, research, or recipe nodes)*:
  * `{ "when": "before" | "after", "prompt": "Optional review instructions" }`.
  * Pauses execution for human review. In headless `run_recipe` (when `use_test_data` is `false`), returns `paused: true`, `paused_at_node_id`, `checkpoint_when`, `checkpoint_prompt`, and `completed_node_ids`; resume with `approved_checkpoints` and `skip_node_ids`.
* **`research` node fields**:
  * `research_mode`: `"interpret"` (workspace files/plots only), `"literature"` (PubMed/GEO/clinical trials/patents/ChEMBL/CIViC/web search), or `"full"` (both).
  * `instructions`: Prompt guiding the research agent.
  * `structured_output`, `structured_fields`, `output_schema`: Optional tabular JSON extraction.
  * `for_each_enabled`, `for_each_limit`, `for_each_target_file`: Optional per-item iteration over an upstream file.
* **`edges`**:
  * Directed connections using `"from"` and `"to"`. Every referenced node `id` must exist.
  * Outgoing edges from a `decision` node specify `"branch": "<branch_name>"` and optional `"loop": true` for bounded loop-back edges.
  * The graph must be an acyclic DAG; the **only** permitted cycle is a bounded loop-back edge owned by a `decision` node (nested or overlapping loops are rejected).

#### Decision Nodes & Bounded Loops

`decision` nodes support 2-branch conditional routing and bounded iterative refinement loops:

```json
{
  "id": "qc_judge",
  "name": "QC Gate",
  "kind": "agent",
  "node_type": "decision",
  "instructions": "Inspect qc_metrics.json and qc_plot.png. Choose 'pass' if mapping rate >= 80% and no severe batch outlier is visible; otherwise choose 'retry' with a concrete parameter adjustment.",
  "decision": {
    "mode": "ai",
    "branches": ["pass", "retry"],
    "max_iterations": 3,
    "on_max_iterations": "checkpoint"
  }
}
```

For offline deterministic checks without LLM calls, use `"mode": "rule"`:

```json
"decision": {
  "mode": "rule",
  "branches": ["pass", "retry"],
  "max_iterations": 3,
  "on_max_iterations": "fail",
  "rule": {
    "kind": "json_field",
    "file": "metrics.json",
    "field": "score",
    "op": ">=",
    "value": 0.85
  }
}
```
*(Supported `rule.kind`: `"json_field"` or `"file_exists"`; supported `op`: `==`, `!=`, `>`, `>=`, `<`, `<=`; `max_iterations`: `1`–`20`; `on_max_iterations`: `"checkpoint"`, `"fail"`, or `"continue"`.)*

Outgoing decision edges:
```json
"edges": [
  { "from": "qc_judge", "to": "tune_params", "branch": "retry", "loop": true },
  { "from": "qc_judge", "to": "downstream_step", "branch": "pass" }
]
```

* **Stateless judge semantics**: A decision node evaluates only forward upstream evidence (never its own prior verdicts) and writes `{slug}_decision.json` (`{ branch, reason, iteration, maxIterations, history }`) to the working directory.
* **Loop feedback**: On iteration 1, loop-back context is suppressed. On iteration 2+, if a `"loop": true` edge targets a `research` node, the runner automatically injects the chosen branch, critique `reason`, prior attempts, and latest loop-body outputs/figures into its upstream context. If the loop targets a `compute` script directly, read `{slug}_decision.json` from the working directory.

#### Composite / Sub-Recipe Nodes

Local composite workflows can orchestrate existing recipes as nodes (`"node_type": "recipe"`, `"kind": "recipe"`):

```json
{
  "id": "run_qc_subrecipe",
  "name": "Run QC Pipeline",
  "kind": "recipe",
  "node_type": "recipe",
  "recipe_id": "universal-eda-for-tables",
  "recipe_inputs": {
    "INPUT_FILE": "normalized_counts.csv"
  }
}
```
Each sub-recipe runs in an isolated `runs/<node_id>/` subfolder. Composite recipes stay in the Local Library; submit improvements to the individual atomic source recipes instead.

---

### 2.3 `template_code/` & Pipeline I/O Contract

Each compute node references a standalone script file under `template_code/`.

#### Critical Node Isolation Rule (`NODE_ISOLATION_RULE`)
1. **Zero Shared Memory**: Nodes run as isolated subprocesses — do not rely on global in-memory state.
2. **Reading Inputs (`input.json`)**:
   * Global bindings and input paths are read from `input.json` in the current working directory. Companion keys use `KEY_description` (e.g., `{ "COUNTS_CSV": "data/counts.csv", "COUNTS_CSV_description": "Raw gene count matrix" }`).
   * Upstream intermediate outputs are read directly from disk by filename (e.g., `readRDS("normalized_counts.rds")`).
3. **Writing Outputs (`output.json` & `*_report.md`)**:
   * Write all output tables, figures, and reports to the current working directory using static filenames (avoid `/tmp` or hardcoded timestamps).
   * Generated artifacts are harvested into `output.json` (`{ "artifacts": [{ "file", "description", "producedBy", "timestamp" }] }`).
   * Name summary markdown reports `*_report.md` so Rolv Desktop and MCP clients surface them automatically.

#### Example R Script (`template_code/step1_qc.R`)
```r
library(jsonlite)

# 1. Read input bindings from input.json
inputs <- jsonlite::fromJSON("input.json")
counts_file <- inputs$COUNTS_CSV
padj_cutoff <- as.numeric(if (!is.null(inputs$PADJ_CUTOFF) && nzchar(inputs$PADJ_CUTOFF)) inputs$PADJ_CUTOFF else 0.05)

# 2. Perform computation
counts <- read.csv(counts_file, row.names = 1, check.names = FALSE)
filtered_counts <- counts[rowSums(counts) > 10, , drop = FALSE]

# 3. Write intermediate outputs to disk for downstream nodes
saveRDS(filtered_counts, file = "normalized_counts.rds")
cat("Normalized counts saved to normalized_counts.rds\n")
```

---

### 2.4 `env/` (Environment Manifests)

Rolv installs recipe dependencies exclusively from these three files under `env/`:

* **`env/python-requirements.txt`**: Third-party Python packages (omit stdlib modules like `os`, `sys`, `json`). Supports version ranges (`pandas>=2.0,<3.0`) and Python runtime pins (`python=3.12`, `python>=3.11`).
* **`env/r-packages.txt`**: R packages as bare CRAN/Bioconductor names (`DESeq2`, `Seurat>=5.0`, `ggplot2`), `r-*` / `bioconductor-*` Conda specs, or `owner/repo` GitHub specs (omit base R packages like `base`, `stats`, `utils`). Version constraints are solved via `micromamba` first and fall back to CRAN/Bioconductor/R-universe by package name. Pin R itself via `r-base=4.4.1` or `r-base>=4.3`.
* **`env/system-tools.txt`**: CLI binaries installed via `micromamba`/Conda (e.g., `samtools`, `bcftools>=1.17`, `fastqc`).

> [!IMPORTANT]
> **Pinning & Portability Rules**:
> * Leave packages **unpinned by default** and use **version ranges** (`>=min`, `>=min,<max`) at known breaking API/ABI boundaries.
> * **Avoid exact pins (`==` or `=x.y.z`)** — especially in `env/system-tools.txt` and Bioconductor packages in `env/r-packages.txt` (flagged by `validate_recipe`), where exact builds frequently fail across OS/CPU architectures (`osx-arm64`, Linux, Windows) and R/Bioconductor releases.
> * **Do not create `env/environment.yml` or `env/environment.yaml`** — Rolv ignores top-level conda YAMLs and flags them as unsupported.
> * Runtime versions can also be pinned in `recipe.md` frontmatter via `python_version` and `r_version`.

---

### 2.5 `test_setup` (Recommended Smoke Test)

Include an optional `test_setup` script (in R, Python, or Bash) to generate small synthetic input files and write `test_input.json` mapping every input key to its test filename or scalar value.

A `test_setup` script can live in:
* The `data_input` node in `workflow.json` (`"test_setup"` + `"test_setup_language"`),
* Root `test_setup.R` / `test_setup.py` / `test_setup.sh` (exported automatically by Rolv Desktop), or
* `template_code/test_setup.{R,py,sh}`.

Including `test_setup` enables one-click **Generate Data** smoke testing in Rolv Desktop and automated end-to-end verification via `run_recipe({ use_test_data: true })` in `rolv-mcp`.

---

### 2.6 `troubleshooting.md` (Optional)

Documents edge cases, past debugging notes, and known runtime fixes. When execution fails, Rolv injects relevant sections of `troubleshooting.md` into the AI auto-healing context.

```markdown
# Troubleshooting Notes

### Low Count Warning
If samples have fewer than 100,000 total reads, DESeq2 size factor estimation may fail.
*Fix:* Check sequencing depth and verify the input matrix contains raw counts, not pre-normalized TPMs.

### R 4.4+ Matrix Compatibility
Ensure `Matrix` is >= 1.6-0 to avoid S4 class dispatch errors in Seurat.
```

---

## 3. Compliance & Portability Rules

Enforced automatically by `validate_recipe`, `patch_recipe_node`, and `save_recipe`:

* **Required files**: Valid `recipe.md` (with `id`, `name`, positive integer `version`, and `type` in `user`/`team`/`validated`) and valid `workflow.json`.
* **Graph integrity**: Valid node IDs, no dangling edges, no incoming edges into `data_input`, acyclic DAG except bounded `decision` loops (`1 <= max_iterations <= 20`), no nested/overlapping loops.
* **Data input contract**: Whenever any script references `input.json`, a `data_input` node with non-empty `bindings` is required.
* **Retrieval-grade descriptions**: Every compute/script node must have a `description` of at least 60 characters and 10 words that does not merely repeat its `name` or `id`.
* **Security & portability**:
  * All script paths must stay within `template_code/` (no `..` traversal).
  * Never hardcode personal absolute paths (`/Users/...`, `/home/...`, `C:\Users\...`) in scripts or `bindings`.
  * Never embed API keys, tokens, or credentials.
  * Scripts must pass Rolv's code safety scanner (no destructive shell commands, privilege escalation, or unsafe system mutations).
* **Warnings**: Undeclared third-party Python imports, missing `test_setup`, top-level `env/environment.yml`, and exact version pins in `env/system-tools.txt` or Bioconductor R packages.

---

## 4. Authoring & Running Recipes

### In Rolv Desktop
1. **Derive on Demand (Chat ➔ Recipe)**: Start with exploratory analysis in chat, then extract the working session into a modular visual DAG.
2. **Visual Designer & Code Editor**: Build and edit nodes (Compute, Research, Decision, Checkpoints, Sub-recipes) with React Flow and CodeMirror.
3. **Automated Manifest & Test Generation**: Saving a recipe extracts imported R/Python dependencies into `env/`, blanks local paths in `bindings`, updates `recipe.md`, and can scaffold `test_setup` scripts.
4. **Pipeline Ingestion**: Import existing **Snakemake** (`Snakefile`), **Nextflow** (`main.nf`), or script folders directly into modular recipes.
5. **Mid-Workflow Entry Matching**: Automatically skips upstream steps when intermediate artifacts are already present.
6. **Sync Docs, Cloud Library & Smart Merge**: Keep `recipe.md` aligned with code diffs via **Sync Docs**, export/import portable folders (with `cloud_id` preservation), and merge upstream updates with **Smart 3-Way Merge**.

### With AI Coding Agents (`rolv-mcp`)
Rolv ships a lightweight stdio MCP server (`rolv-mcp`) exposing the canonical specification (`rolv://spec/recipe-format` / `get_recipe_spec`) and tools (`search_recipes`, `pull_recipe`, `inspect_recipe`, `validate_recipe`, `patch_recipe_node`, `run_recipe`, `save_recipe`).

Recommended agent authoring loop:
1. Call `get_recipe_spec` (or read `rolv://spec/recipe-format`).
2. Create files or update existing script nodes with `patch_recipe_node`.
3. Run `validate_recipe` until `valid: true` with zero errors.
4. Run `run_recipe` (with `use_test_data: true` or sample inputs) to verify execution.
5. Call `save_recipe` to push the validated recipe into Rolv Desktop's Local Library, then review diffs, run **Sync Docs**, and publish.
