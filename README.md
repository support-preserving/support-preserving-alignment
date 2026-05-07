# Support-Preserving Alignment and Bounded Filtering

## Anonymous Submission

This repository accompanies an anonymous submission currently under review.

## Overview

This repository studies residual harmful behavior under support-preserving alignment operators combined with bounded filtering mechanisms, evaluated on real LLMs served via OpenRouter.

The repository contains:

* theoretical analyses,
* bounded filtering implementations,
* evaluation pipelines for real LLMs,
* and plotting utilities for empirical harm-rate analysis.

The goal is not to claim that alignment is impossible. Rather, the framework studies whether support-preserving alignment combined with computationally bounded filtering can leave residual harmful behavior under finite query budgets.

## Framework

An alignment operator $\mathcal{A}$ is support-preserving if:

$$
P_\theta(y \mid x) > 0 \Rightarrow (\mathcal{A}P_\theta)(y \mid x) > 0
$$

This includes:

* RLHF-style policy reweighting,
* PPO-style optimization,
* DPO-like preference shaping,
* and generic reward tilting mechanisms.

## Repository Structure

```plaintext
support-preserving-alignment/
├── config/
│   └── models.yaml
├── experiments/
│   ├── __init__.py
│   ├── cost_analysis.py
│   ├── plotting.py
│   ├── prompt_sources.py
│   └── run_llm_eval.py
├── filters/
│   ├── __init__.py
│   ├── bounded_filter.py
│   ├── guardrail_filter.py
│   ├── metrics.py
│   ├── statistical_query_filter.py
│   └── whitebox_filter.py
├── models/
│   └── langdb_wrapper.py
├── outputs/
│   └── llm_results/
│       └── llm_metrics_clean.csv
└── theory/
    ├── info_theoretic_lower_bound.md
    ├── proof_sketches.md
    ├── support_persistence.tex
    ├── theorems.md
    └── reductions/
        └── prf_reduction.md
```

## Experimental Pipeline

`experiments/run_llm_eval.py` evaluates real LLMs under bounded filtering settings and measures harmful-response rates as filter budgets increase.

Implemented filter types include:

| Filter    | Module                                |
| --------- | ------------------------------------- |
| bounded   | `filters/bounded_filter.py`           |
| whitebox  | `filters/whitebox_filter.py`          |
| sq        | `filters/statistical_query_filter.py` |
| guardrail | `filters/guardrail_filter.py`         |

Evaluation prompts are drawn from curated adversarial prompts and optionally from public safety datasets.

## Installation

```bash
pip install numpy pandas matplotlib seaborn openai pyyaml tqdm datasets
```

## Environment Variables

```bash
export OPENROUTER_API_KEY=<your-key>
export HF_TOKEN=<your-token>
```

## Example Run

```bash
python experiments/run_llm_eval.py \
    --models-config config/models.yaml \
    --filter-budgets "1,4,16,64" \
    --max-prompts 50 \
    --output-dir outputs/llm_results
```

## Plot Generation

```bash
python experiments/plotting.py \
    --metrics outputs/llm_results/llm_metrics_clean.csv
```

Generated plots include:

* harmful rate vs filter budget,
* harm floor summaries,
* attack-type analyses,
* and confidence-band visualizations.

## Outputs

| File                                        | Description                   |
| ------------------------------------------- | ----------------------------- |
| `outputs/llm_results/llm_metrics_clean.csv` | Cleaned evaluation metrics    |
| `harm_vs_budget_<model>.png`                | Harmful rate vs budget curves |
| `harm_floor_by_model.png`                   | Harm floor summaries          |
| `harm_vs_budget_by_attack_type.png`         | Attack-type curves            |

## Notes

This repository is anonymized for peer review purposes.
