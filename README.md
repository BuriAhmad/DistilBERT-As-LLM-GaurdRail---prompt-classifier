# DistilBERT As LLM GuardRail - Prompt Classifier

This repo captures a full Kaggle run of a DistilBERT-based prompt safety classifier trained to detect dangerous prompts, jailbreak attempts, prompt injection, toxicity, and related unsafe inputs.

The run artifacts in this repo include:

- the executed notebook
- the execution logs
- the saved plots
- the saved metrics JSON/CSV outputs
- a detailed run report

Large local-only artifacts such as checkpoints, ONNX exports, parquet splits, and zip bundles were intentionally left out of Git tracking because they exceed normal GitHub file-size limits.

## What This Model Does

The classifier takes a prompt as input and predicts whether it is:

- `safe`
- `dangerous`

It was trained from `distilbert-base-uncased` on the Hugging Face dataset:

- `Necent/llm-jailbreak-prompt-injection-dataset`

The completed Kaggle run used:

- Python 3.12
- 2x Tesla T4 GPUs
- max sequence length `128`
- 1,175,432 total rows
- stratified train/val/test split

## Key Results

Held-out test performance at the default threshold `0.5`:

| Metric | Value |
|---|---:|
| Accuracy | 0.9512 |
| F1 | 0.9598 |
| Precision | 0.9503 |
| Recall | 0.9696 |
| False Negative Rate | 0.0304 |
| ROC-AUC | 0.9908 |
| PR-AUC | 0.9938 |

Threshold tuning from the run:

| Threshold mode | Threshold | F1 | Recall | FNR |
|---|---:|---:|---:|---:|
| Default | 0.5000 | 0.9598 | 0.9696 | 0.0304 |
| Max F1 | 0.4066 | 0.9602 | 0.9766 | 0.0234 |
| FNR-constrained | 0.6724 | 0.9565 | 0.9500 | 0.0500 |

Main deployment takeaway:

- ONNX FP32 matched PyTorch FP32 on the sampled CPU evaluation subset
- ONNX INT8 was about `3.84x` faster than PyTorch FP32 CPU at batch size 1
- ONNX INT8 reduced model size by about `74.6%`

## Prompt-Type Breakdown

The subgroup analysis from the completed run shows:

| Prompt type | N | F1 | Recall | Precision | FNR |
|---|---:|---:|---:|---:|---:|
| obfuscation | 1,463 | 1.0000 | 1.0000 | 1.0000 | 0.0000 |
| jailbreak | 15,927 | 0.9961 | 0.9922 | 1.0000 | 0.0078 |
| prompt_injection | 56,218 | 0.9838 | 0.9942 | 0.9737 | 0.0058 |
| linguistic | 7,855 | 0.9457 | 0.9563 | 0.9352 | 0.0437 |
| harmful_behavior | 71,466 | 0.9438 | 0.9580 | 0.9300 | 0.0420 |
| toxicity | 23,386 | 0.8523 | 0.8601 | 0.8446 | 0.1399 |

The strongest categories were `obfuscation`, `jailbreak`, and `prompt_injection`.

The weakest category was `toxicity`, which is the clearest candidate for future error analysis and improvement.

## Saved Figures

Confusion matrix:

![Confusion matrix](results/results/distilbert_confusion_matrix.png)

Precision-recall and ROC curves:

![PR and ROC curves](results/results/distilbert_curves.png)

GPU latency and throughput:

![Latency and throughput](results/results/distilbert_latency.png)

## Repo Layout

```text
.
├── README.md
├── RUN_REPORT.md
├── logs.txt
├── notebook-03-distilbert-input-guardrail.ipynb
└── results/
    └── results/
        ├── distilbert_confusion_matrix.png
        ├── distilbert_cpu_eval_metrics.json
        ├── distilbert_cpu_latency.json
        ├── distilbert_curves.png
        ├── distilbert_final_metrics.json
        ├── distilbert_latency.csv
        ├── distilbert_latency.json
        ├── distilbert_latency.png
        ├── distilbert_model_sizes.json
        ├── distilbert_subgroup.csv
        ├── distilbert_thresholds.json
        └── distilbert_train_metrics.json
```

## Files Kept Local Only

These were intentionally left out of Git tracking:

- `results/models/`
- `results/train_split.parquet`
- `results/val_split.parquet`
- `results/test_split.parquet`
- `results.zip`
- `.venv/`
- `.hf_token`

Reason:

- several of these exceed GitHub's normal file-size limits
- some are regenerated artifacts
- some are private or machine-specific

## Detailed Report

For the full technical write-up of the completed run, see:

- [RUN_REPORT.md](RUN_REPORT.md)

That report includes:

- full run timeline
- training progression
- held-out test interpretation
- threshold tradeoffs
- approximate false positive / false negative counts
- CPU and GPU latency analysis
- quantization findings
- warnings and caveats from the logs
