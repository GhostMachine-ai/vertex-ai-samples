# CLAUDE.md — AI Assistant Guide for vertex-ai-samples

This file provides context for AI assistants working in this repository.

## Repository Overview

**GoogleCloudPlatform/vertex-ai-samples** is a collection of Jupyter notebooks, code samples, and tutorials demonstrating how to build, train, deploy, and manage ML and generative AI workflows using [Google Cloud Vertex AI](https://cloud.google.com/vertex-ai). The primary artifact type is `.ipynb` Jupyter notebooks written in Python 3.

This is not a library or application codebase — it is a **documentation and sample code repository**. Changes almost always involve adding or modifying notebooks.

---

## Repository Structure

```
vertex-ai-samples/
├── notebooks/
│   ├── official/               # Google-curated notebooks (one per Vertex AI service/feature)
│   │   ├── automl/
│   │   ├── bigquery_ml/
│   │   ├── custom/
│   │   ├── datasets/
│   │   ├── experiments/
│   │   ├── explainable_ai/
│   │   ├── feature_store/
│   │   ├── feature_store_legacy/
│   │   ├── forecasting/
│   │   ├── generative_ai/
│   │   ├── model_evaluation/
│   │   ├── model_monitoring/
│   │   ├── model_monitoring_v2/
│   │   ├── model_registry/
│   │   ├── pipelines/
│   │   ├── prediction/
│   │   ├── ray_on_vertex_ai/
│   │   ├── reduction_server/
│   │   ├── sdk/
│   │   ├── tabnet/
│   │   ├── tabular_workflows/
│   │   ├── tensorboard/
│   │   ├── training/
│   │   ├── vector_search/
│   │   ├── vizier/
│   │   └── workbench/
│   ├── community/              # Community-contributed notebooks
│   │   ├── model_garden/       # Third-party & OSS models on Vertex AI (Anthropic, Llama, Mistral, etc.)
│   │   ├── generative_ai/
│   │   ├── experiments/
│   │   └── ...
│   ├── notebook_template.ipynb              # Required starting point for new official notebooks
│   ├── notebook_template_review.py          # Automated conformance checker
│   └── notebook_template_writing_guidelines.md  # Style guide
├── community-content/          # Tutorials and sample code contributed by community
│   ├── vertex_model_garden/
│   ├── pytorch_*/
│   ├── sklearn_*/
│   └── ...
├── .cloud-build/               # Notebook execution and testing infrastructure (internal)
│   ├── notebook-execution-test-cloudbuild.yaml   # Cloud Build config (24h timeout)
│   ├── execute_changed_notebooks_cli.py           # CLI: execute changed notebooks
│   ├── execute_changed_notebooks_helper.py        # Concurrent execution logic
│   ├── execute_notebook_cli.py                    # CLI: single notebook execution
│   ├── execute_notebook_helper.py                 # Execution helper
│   ├── execute_notebook_remote.py                 # Remote execution with auth
│   ├── requirements.txt                           # Python deps for test infra
│   ├── cleanup/                                   # GCP resource cleanup scripts
│   │   ├── cleanup.py
│   │   └── resource_cleanup_manager.py
│   ├── tests/                                     # Tests for build utilities
│   │   ├── select_notebooks_test.py
│   │   └── flaky.py
│   └── utils/                                     # Notebook processing utilities
│       └── tests/
├── .github/
│   ├── workflows/
│   │   ├── ci.yaml             # GitHub Actions CI (runs on every PR)
│   │   └── linter/
│   │       ├── run_linter.sh   # Main linting script
│   │       └── requirements.txt
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE.md
├── CONTRIBUTING.md
├── CODEOWNERS
├── renovate.json               # Dependency updates config (ignores notebooks/ and community-content/)
└── README.md
```

---

## Development Workflow

### Creating or modifying notebooks

1. **One notebook per PR** — for `notebooks/official/`, submit only one notebook per pull request.
2. **Use the template** — new official notebooks must start from `notebooks/notebook_template.ipynb`.
3. **Run linting locally before pushing** — see [Code Quality Checks](#code-quality-checks).
4. **Add to CODEOWNERS** — add the notebook path to the appropriate `CODEOWNERS` file in `notebooks/official/`, `notebooks/community/`, or `community-content/`.
5. **Clean up resources** — notebooks must delete all GCP artifacts they create (datasets, endpoints, models, etc.) in a cleanup section at the end.

### Branch workflow

- The default branch is `main`.
- All contributions go through pull requests.
- CI runs automatically on every PR.

---

## Code Quality Checks

CI runs on every PR via `.github/workflows/ci.yaml`. It only checks notebooks that changed relative to `main`.

### Install linting tools

```shell
pip3 install -U -r .github/workflows/linter/requirements.txt
```

Linting dependencies (pinned versions):
- `black==26.1.0`
- `pyupgrade==3.21.2`
- `isort==7.0.0`
- `flake8==7.3.0`
- `nbqa==1.9.1`
- `git+https://github.com/tensorflow/docs` (provides `nbfmt`)

### Run linting locally

```shell
# Auto-fix mode (modifies notebooks in place)
.github/workflows/linter/run_linter.sh path/to/notebook.ipynb

# Test mode (check only, no modifications — matches what CI runs)
.github/workflows/linter/run_linter.sh -t path/to/notebook.ipynb
```

The linter runs four tools via `nbqa` on each notebook:
1. `nbfmt` — notebook formatting (TensorFlow docs standard)
2. `black` — Python code formatting (auto-fix only, not in test mode)
3. `pyupgrade` — upgrade Python syntax to modern idioms
4. `isort` — import sorting
5. `flake8` — linting (ignores: W391, E501, F821, E402, F404, W503, E203, E722, W293, W291)

### Docker-based linting (matches CI exactly)

```shell
docker run -v ${PWD}:/setup/app gcr.io/cloud-devrel-public-resources/notebook_linter:latest your_notebook.ipynb
```

---

## Notebook Template Structure

Official notebooks must follow a strict cell ordering validated by `notebook_template_review.py`. The required structure is:

| Order | Cell | Required? | Notes |
|-------|------|-----------|-------|
| 1 | Copyright cell | Required | Google LLC copyright header |
| 2 | Notices cell | Optional | "This notebook has been tested..." |
| 3 | Title (H1) + links | Required | GitHub, Colab, Colab Enterprise, Workbench links |
| 4 | Table of contents | Optional | |
| 5 | Test environment notice | Optional | |
| 6 | `## Overview` | Required | Must end with `Learn more about [Product](url)` |
| 7 | `### Objective` | Required | Must include desc, "This tutorial uses...", "The steps performed..." |
| 8 | `### Recommendations` | Optional | |
| 9 | `### Dataset` or `### Model` | Required | |
| 10 | `### Costs` | Required | Must mention all billed services |
| 11 | Setup local environment | Optional | |
| 12 | Helpers | Optional | |
| 13 | `## Install...` | Required | Single `pip3 install -q {USER_FLAG} ...` cell |
| 14 | `### Restart the kernel` | Required | Code cell to restart kernel |
| 15 | Package versions check | Optional | |
| 16 | `## Before you begin` | Required | Google Cloud project setup |
| 17 | `### Enable APIs` | Optional | |
| 18 | `#### Set your project ID` | Required | Must match exact template code |

### Installation cell template

```python
import os

# The Vertex AI Workbench notebook product has specific requirements
IS_WORKBENCH_NOTEBOOK = os.getenv("DL_ANACONDA_HOME") and not os.getenv("VIRTUAL_ENV")
IS_USER_MANAGED_WORKBENCH_NOTEBOOK = os.path.exists("/opt/deeplearning/metadata/env_version")

# Vertex AI Workbench Notebooks requires using pip3
# Colab, create a virtual environment to avoid conflicts
USER_FLAG = ""
if IS_WORKBENCH_NOTEBOOK:
    USER_FLAG = "--user"

! pip3 install --upgrade --quiet google-cloud-aiplatform {USER_FLAG}
```

### Required header links (in the title cell)

Every official notebook needs all three links:
- **GitHub**: `https://github.com/GoogleCloudPlatform/vertex-ai-samples/blob/main/notebooks/<path>`
- **Colab**: `https://colab.research.google.com/github/GoogleCloudPlatform/vertex-ai-samples/blob/main/notebooks/<path>`
- **Vertex AI Workbench**: `https://console.cloud.google.com/vertex-ai/workbench/deploy-notebook?download_url=https://raw.githubusercontent.com/GoogleCloudPlatform/vertex-ai-samples/main/notebooks/<path>`

---

## Writing Style Conventions

All notebooks (especially official) must follow these rules, enforced by `notebook_template_review.py`:

### Voice and tense
- **Present tense only** — "You receive a response" not "You will receive a response"
- **Active voice** — "The service processes the request" not "The request is processed by the service"
- **Second person** — Use "you" / "update the field" not "we", "let's", "we'll"
- **No future tense** — avoid "will" and "would"
- **No first person** — avoid "we" and "let's"
- **No TODO/WIP** markers in submitted notebooks

### Headings
- Use **sentence case**: "Train the model" not "Train the Model"
- H1 (`#`) for title only (one per notebook)
- H2 (`##`) and H3 (`###`) for sections
- Allowed acronyms in headings (do not lowercase): `E2E`, `Vertex`, `AutoML`, `ML`, `AI`, `GCP`, `API`, `SDK`, `NVIDIA`, `GPU`, `TensorFlow`, `PyTorch`

### Code style
- Python 3 compatible code only
- Follow [Google Python Style Guide](https://github.com/google/styleguide/blob/gh-pages/pyguide.md)
- Keep cells small (max ~20 lines per cell)
- Put all installs and imports in a setup section
- Use `pip3` (not `pip`) with `-q` flag and `{USER_FLAG}` variable
- Write code optimized for clarity, not performance

### Required branding names (common mistakes to avoid)

| Wrong | Correct |
|-------|---------|
| Vertex SDK | Vertex AI SDK |
| Vertex Training | Vertex AI Training |
| Vertex Prediction | Vertex AI Inference |
| GCS | Cloud Storage |
| Google Cloud Storage | Cloud Storage |
| BQ | BigQuery |
| Bigquery / Big Query | BigQuery |
| BQML | BigQuery ML |
| Pytorch | PyTorch |
| Tensorflow / Tensorboard | TensorFlow / Vertex AI TensorBoard |
| Sklearn / sklearn | scikit-learn |
| AutoML Image | AutoML Vision |
| AutoML Language | AutoML Natural Language |
| Google Cloud Notebooks | Vertex AI Workbench Notebooks |

---

## Automated Notebook Review Tool

`notebooks/notebook_template_review.py` validates notebooks for template conformance.

```shell
# Review a single notebook for errors
python3 notebooks/notebook_template_review.py --notebook path/to/notebook.ipynb --errors

# Review all notebooks in a directory
python3 notebooks/notebook_template_review.py --notebook-dir notebooks/official/automl --errors

# Auto-fix issues where possible
python3 notebooks/notebook_template_review.py --notebook path/to/notebook.ipynb --fix

# Generate markdown index for a directory
python3 notebooks/notebook_template_review.py --notebook-dir notebooks/official --repo --title --desc
```

---

## Official vs Community Notebooks

| | `notebooks/official/` | `notebooks/community/` | `community-content/` |
|---|---|---|---|
| Template required | Yes | No | No |
| Linting required | Yes | Yes | Yes |
| Tech writer review | Often required | Not required | Not required |
| One per PR | Yes | No | No |
| Scope | Single feature/service | Broader | Any format |

---

## Notebook Scope Guidelines (Official Only)

- **Narrow focus**: Each notebook highlights one Vertex AI product/feature combination
- **Training notebooks**: Embed small scripts inline with `%writefile`; use Vertex AI SDK for training; upload to Model Registry; include evaluation; optionally download and test locally
- **Evaluation notebooks**: Start with a pretrained model; upload to Model Registry; perform and review evaluation; attach results to Model Registry entry
- **Prediction notebooks**: Start with a pretrained model; upload to Model Registry; deploy and test (online) or submit and review (batch)
- **No kitchen-sink notebooks**: Don't combine training + deployment + prediction in one notebook; create separate notebooks for each phase

---

## CI Pipeline Details

The GitHub Actions workflow (`.github/workflows/ci.yaml`) runs on every PR:

1. Sets up Python 3.12
2. Checks out the PR branch with full history
3. Fetches the `main` branch for diff comparison
4. Installs linting requirements
5. Runs `.github/workflows/linter/run_linter.sh -t` in test mode

The linter finds all `.ipynb` files changed relative to `main` and checks each one. If any check fails, the PR cannot be merged.

To restart a stuck CI run, add `/gcbrun` as a PR comment.

---

## Notebook Execution Testing (Cloud Build)

In addition to linting, official notebooks are executed end-to-end via Google Cloud Build. This infrastructure lives in `.cloud-build/` and is run by Google internally (not required for contributors to run locally).

Key scripts:
- `execute_changed_notebooks_cli.py` — detects and runs notebooks changed relative to `main`
- `execute_notebook_cli.py` — runs a single notebook via papermill
- `cleanup/cleanup.py` — deletes GCP resources (datasets, endpoints, models) created by notebooks

**Cloud Build config** (`notebook-execution-test-cloudbuild.yaml`):
- Timeout: 86400s (24 hours)
- Steps: Python version check → git fetch → virtualenv → pip install → notebook execution
- Configurable via substitution variables: `_PRIVATE_POOL_NAME`, GCS bucket, region, service account, VPC network
- Environment variable `IS_TESTING=1` is set during execution

**Notebook parameterization** — notebooks use `#@param` Colab-style annotations so test infrastructure can substitute `PROJECT_ID`, `REGION`, `BUCKET_URI`, and `SERVICE_ACCOUNT` automatically.

To restart a stuck Cloud Build execution from within a PR, comment `/gcbrun`. To cancel, navigate to the Cloud Build history page from the PR check details and select Cancel.

---

## Key Files for AI Assistants

| File | Purpose |
|------|---------|
| `notebooks/notebook_template.ipynb` | Template to copy for new official notebooks |
| `notebooks/notebook_template_writing_guidelines.md` | Full writing style guide |
| `notebooks/notebook_template_review.py` | Automated conformance validator (run to check your notebook) |
| `.github/workflows/linter/run_linter.sh` | Linting script (run locally before pushing) |
| `.github/workflows/linter/requirements.txt` | Linting tool versions |
| `CONTRIBUTING.md` | Contribution instructions |
| `.github/PULL_REQUEST_TEMPLATE.md` | PR checklist |

---

## Common Tasks

### Add a new official notebook

1. Copy `notebooks/notebook_template.ipynb` to `notebooks/official/<category>/my_notebook.ipynb`
2. Follow the template structure and writing guidelines
3. Add an entry to `notebooks/official/CODEOWNERS`
4. Run linting: `.github/workflows/linter/run_linter.sh my_notebook.ipynb`
5. Verify it runs successfully in Colab
6. Submit a PR with the single notebook

### Add a community notebook or content

1. Place in `notebooks/community/<category>/` or `community-content/<descriptive-name>/`
2. Add to `notebooks/community/CODEOWNERS` or `community-content/CODEOWNERS`
3. Run linting to verify it passes
4. Submit PR

### Fix linting errors

```shell
# Install linting tools
pip3 install -U -r .github/workflows/linter/requirements.txt

# Run linter in auto-fix mode
.github/workflows/linter/run_linter.sh path/to/notebook.ipynb

# Check what remains
.github/workflows/linter/run_linter.sh -t path/to/notebook.ipynb
```

### Check notebook conformance

```shell
python3 notebooks/notebook_template_review.py --notebook path/to/notebook.ipynb --errors
```
