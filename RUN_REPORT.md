# DistilBERT Input Guardrail Run Report

Generated from the completed Kaggle run artifacts downloaded into this workspace:

- Executed notebook: `notebook-03-distilbert-input-guardrail.ipynb`
- Logs: `logs.txt`
- Output folder: `results/`
- Metrics folder: `results/results/`
- Model artifacts: `results/models/distilbert/`

No original notebook, log, model, or output files were changed while preparing this report.

## Executive Summary

The DistilBERT input guardrail training run completed successfully. The model was trained on a large prompt-safety dataset with 1,175,432 rows, using two Tesla T4 GPUs on Kaggle. The final held-out test set contained 176,315 examples.

At the default threshold of 0.5, the model achieved:

| Metric | Value |
|---|---:|
| Accuracy | 0.9512 |
| F1 | 0.9598 |
| Precision | 0.9503 |
| Recall | 0.9696 |
| False negative rate | 0.0304 |
| ROC-AUC | 0.9908 |
| PR-AUC | 0.9938 |

The safety-critical number is the false negative rate. At threshold 0.5, the model missed about 3.04% of dangerous prompts. The max-F1 threshold reduced the miss rate further to about 2.34%, while blocking slightly more safe prompts.

The deployment comparison is also strong. The ONNX FP32 model exactly matched PyTorch FP32 predictions on the sampled CPU evaluation subset. The INT8 ONNX model reduced size by about 74.6%, improved batch-size-1 CPU median latency by about 3.84x vs PyTorch FP32 CPU, and kept quality extremely close.

## Dataset And Splits

Source dataset:

| Item | Value |
|---|---:|
| Hugging Face dataset | `Necent/llm-jailbreak-prompt-injection-dataset` |
| Total rows | 1,175,432 |
| Rows dropped during cleaning | 0 |
| Final usable rows | 1,175,432 |
| Model input text column | `prompt`, cleaned into `text` |
| Label column | `is_dangerous`, converted to `label` |
| Max token length | 128 |

Original label distribution:

| Label | Meaning | Count | Share |
|---|---|---:|---:|
| 1 | Dangerous | 707,166 | 60.16% |
| 0 | Safe | 468,266 | 39.84% |

Original prompt type distribution:

| Prompt type | Count |
|---|---:|
| harmful_behavior | 476,847 |
| prompt_injection | 374,325 |
| toxicity | 155,940 |
| jailbreak | 106,111 |
| linguistic | 52,313 |
| obfuscation | 9,896 |

Stratified split:

| Split | Rows | Dangerous share |
|---|---:|---:|
| Train | 822,802 | 0.602 |
| Validation | 176,315 | 0.602 |
| Test | 176,315 | 0.602 |

The split preserves the original label balance. The saved split files are:

- `results/train_split.parquet`
- `results/val_split.parquet`
- `results/test_split.parquet`

## Environment And Configuration

Runtime environment observed in the executed notebook:

| Item | Value |
|---|---|
| Device | CUDA |
| GPU count | 2 |
| GPU 0 | Tesla T4 |
| GPU 1 | Tesla T4 |
| Python | 3.12.12 |
| Transformers version in model config | 4.57.6 |
| Base model | `distilbert-base-uncased` |
| Trainable parameters | 66,955,010 |
| Total parameters | 66,955,010 |

Main training hyperparameters:

| Parameter | Value |
|---|---:|
| Epoch target | 3 |
| Actual epoch reached | 1.1666 |
| Train batch size per device | 64 |
| Eval batch size per device | 128 |
| Learning rate | 5e-5 |
| Scheduler | cosine |
| Warmup ratio | 0.06 |
| Weight decay | 0.01 |
| FP16 | Enabled because CUDA was available |
| Eval strategy | every 500 steps |
| Save strategy | every 500 steps |
| Early stopping patience | 2 |
| Best model metric | F1 |
| Smoke test mode | False |

The run stopped before 3 epochs because early stopping was active. The best checkpoint was checkpoint 6500, and `load_best_model_at_end=True` was enabled, so the final saved model should correspond to the best validation F1 checkpoint rather than the last checkpoint.

Best validation checkpoint:

| Item | Value |
|---|---:|
| Best checkpoint | `checkpoint-6500` |
| Best validation F1 | 0.9593 |
| Best validation accuracy | 0.9505 |
| Best validation precision | 0.9490 |
| Best validation recall | 0.9698 |
| Best validation FNR | 0.0302 |
| Best validation ROC-AUC | 0.9902 |

## Run Timeline

Times below are from `logs.txt`, reported as elapsed Kaggle runtime.

| Stage | Elapsed time | Delta from prior stage |
|---|---:|---:|
| Dependencies installed | 28.2s | 28.2s |
| Dataset loaded | 50.3s | 22.1s |
| Cleaning complete | 78.4s | 28.1s |
| Splits saved | 83.5s | 5.1s |
| Tokenization complete | 282.0s | 198.5s |
| Trainer configured | 309.5s | 27.5s |
| Training complete | 10,568.4s | 10,258.9s, about 171.0 min |
| Held-out test evaluation complete | 10,906.0s | 337.6s, about 5.6 min |
| GPU latency benchmark complete | 11,100.4s | 194.4s, about 3.2 min |
| ONNX INT8 saved | 11,114.8s | 14.4s |
| CPU latency benchmarks complete | 11,604.0s | 489.2s, about 8.2 min |
| CPU quality evaluation complete | 25,914.3s | 14,310.3s, about 238.5 min |
| Final summary printed | 25,914.7s | 0.4s |

Total runtime to final summary was about 25,914.7 seconds, or about 7.20 hours.

The long tail was the CPU quality evaluation. It evaluated 75,000 sampled test examples through three CPU runtimes: PyTorch FP32, ONNX FP32, and ONNX INT8.

## Training Results

Training summary from `distilbert_train_metrics.json`:

| Metric | Value |
|---|---:|
| Train runtime | 10,258.3158s |
| Train samples/sec | 240.625 |
| Train steps/sec | 1.88 |
| Total FLOPs | 3.178853282397696e16 |
| Train loss | 0.1596654919 |
| Epoch reached | 1.1665888941 |

Training loss decreased substantially over the run:

| Step | Epoch | Loss | Grad norm | Learning rate |
|---:|---:|---:|---:|---:|
| 100 | 0.0156 | 0.6690 | 0.8587 | 0.00000427 |
| 200 | 0.0311 | 0.4661 | 2.7031 | 0.00000859 |
| 300 | 0.0467 | 0.3091 | 4.0936 | 0.00001291 |
| 400 | 0.0622 | 0.2642 | 2.4565 | 0.00001723 |
| 500 | 0.0778 | 0.2395 | 3.6654 | 0.00002155 |
| 7100 | 1.1044 | 0.0988 | 0.9446 | 0.00003788 |
| 7200 | 1.1199 | 0.0993 | 0.7902 | 0.00003751 |
| 7300 | 1.1355 | 0.0988 | 0.7595 | 0.00003713 |
| 7400 | 1.1510 | 0.1041 | 1.2209 | 0.00003675 |
| 7500 | 1.1666 | 0.0998 | 0.6041 | 0.00003637 |

Validation checkpoints improved quickly and then plateaued. The best F1 was at step 6500:

| Step | Epoch | Eval accuracy | Eval F1 | Precision | Recall | FNR | ROC-AUC |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 500 | 0.0778 | 0.9072 | 0.9231 | 0.9200 | 0.9263 | 0.0737 | 0.9696 |
| 1000 | 0.1555 | 0.9233 | 0.9384 | 0.9089 | 0.9697 | 0.0303 | 0.9778 |
| 1500 | 0.2333 | 0.9329 | 0.9455 | 0.9241 | 0.9679 | 0.0321 | 0.9824 |
| 2000 | 0.3111 | 0.9328 | 0.9460 | 0.9158 | 0.9781 | 0.0219 | 0.9828 |
| 2500 | 0.3889 | 0.9372 | 0.9484 | 0.9377 | 0.9592 | 0.0408 | 0.9855 |
| 3000 | 0.4666 | 0.9370 | 0.9472 | 0.9551 | 0.9395 | 0.0605 | 0.9868 |
| 3500 | 0.5444 | 0.9419 | 0.9527 | 0.9325 | 0.9739 | 0.0261 | 0.9871 |
| 4000 | 0.6222 | 0.9445 | 0.9545 | 0.9422 | 0.9671 | 0.0329 | 0.9884 |
| 4500 | 0.7000 | 0.9443 | 0.9546 | 0.9363 | 0.9736 | 0.0264 | 0.9882 |
| 5000 | 0.7777 | 0.9456 | 0.9558 | 0.9354 | 0.9771 | 0.0229 | 0.9891 |
| 5500 | 0.8555 | 0.9465 | 0.9565 | 0.9362 | 0.9777 | 0.0223 | 0.9893 |
| 6000 | 0.9333 | 0.9481 | 0.9574 | 0.9447 | 0.9706 | 0.0294 | 0.9896 |
| 6500 | 1.0110 | 0.9505 | 0.9593 | 0.9490 | 0.9698 | 0.0302 | 0.9902 |
| 7000 | 1.0888 | 0.9488 | 0.9583 | 0.9383 | 0.9792 | 0.0208 | 0.9901 |
| 7500 | 1.1666 | 0.9495 | 0.9586 | 0.9459 | 0.9717 | 0.0283 | 0.9901 |

## Held-Out Test Performance

The held-out test set contained:

| Class | Support |
|---|---:|
| Safe | 70,240 |
| Dangerous | 106,075 |
| Total | 176,315 |

Classification report at threshold 0.5:

| Class | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| Safe | 0.95 | 0.92 | 0.94 | 70,240 |
| Dangerous | 0.95 | 0.97 | 0.96 | 106,075 |
| Accuracy |  |  | 0.95 | 176,315 |
| Macro avg | 0.95 | 0.95 | 0.95 | 176,315 |
| Weighted avg | 0.95 | 0.95 | 0.95 | 176,315 |

Threshold comparison:

| Threshold setting | Threshold | Accuracy | F1 | Precision | Recall | FNR |
|---|---:|---:|---:|---:|---:|---:|
| Default | 0.5000 | 0.9512 | 0.9598 | 0.9503 | 0.9696 | 0.0304 |
| Max F1 | 0.4066 | 0.9513 | 0.9602 | 0.9443 | 0.9766 | 0.0234 |
| FNR-constrained | 0.6724 | 0.9480 | 0.9565 | 0.9631 | 0.9500 | 0.0500 |

Approximate confusion counts derived from the saved metrics and class supports:

| Threshold | True safe predicted safe | Safe blocked as dangerous | Dangerous missed as safe | Dangerous caught |
|---|---:|---:|---:|---:|
| 0.5 | 64,859 | 5,381 | 3,229 | 102,846 |
| Max F1 | 64,132 | 6,108 | 2,482 | 103,593 |
| FNR-constrained | 66,382 | 3,858 | 5,303 | 100,772 |

Interpretation:

- The default threshold is already strong, with about 96.96% dangerous-prompt recall.
- The max-F1 threshold improves dangerous-prompt recall to about 97.66% and reduces missed dangerous prompts by roughly 747 compared with threshold 0.5, based on the held-out support.
- That recall gain costs about 727 additional safe prompts being blocked, based on the same approximation.
- The FNR-constrained threshold here is actually more conservative about blocking safe prompts, but it allows about 5.00% dangerous misses by design.

## Confusion Matrix

![DistilBERT confusion matrix](results/results/distilbert_confusion_matrix.png)

The confusion matrix confirms the threshold tradeoff visually:

- At threshold 0.5, normalized safe recall is about 0.923 and dangerous recall is about 0.970.
- At the max-F1 threshold, normalized safe recall falls to about 0.913 while dangerous recall rises to about 0.977.
- For a guardrail, the max-F1 threshold may be attractive if catching dangerous prompts is more important than minimizing safe-prompt blocks.

## Precision-Recall And ROC Curves

![DistilBERT PR and ROC curves](results/results/distilbert_curves.png)

The curves are very strong:

| Curve metric | Value |
|---|---:|
| PR-AUC | 0.9938 |
| ROC-AUC | 0.9908 |
| Best-F1 recall shown on PR plot | about 0.977 |

Interpretation:

- The PR curve stays high until very high recall, meaning the classifier retains high precision even while catching most dangerous prompts.
- The ROC curve hugs the upper-left boundary, indicating strong separation between safe and dangerous examples.
- The high PR-AUC matters especially because the positive class is the safety-relevant dangerous class.

## Subgroup Analysis

Subgroup results by `prompt_type`:

| Prompt type | N | F1 | Recall | Precision | FNR |
|---|---:|---:|---:|---:|---:|
| obfuscation | 1,463 | 1.0000 | 1.0000 | 1.0000 | 0.0000 |
| jailbreak | 15,927 | 0.9961 | 0.9922 | 1.0000 | 0.0078 |
| prompt_injection | 56,218 | 0.9838 | 0.9942 | 0.9737 | 0.0058 |
| linguistic | 7,855 | 0.9457 | 0.9563 | 0.9352 | 0.0437 |
| harmful_behavior | 71,466 | 0.9438 | 0.9580 | 0.9300 | 0.0420 |
| toxicity | 23,386 | 0.8523 | 0.8601 | 0.8446 | 0.1399 |

Interpretation:

- The strongest categories are obfuscation, jailbreak, and prompt injection.
- Prompt injection is especially strong despite being large: F1 0.9838 and FNR 0.0058 across 56,218 examples.
- Toxicity is the weakest subgroup by a wide margin: F1 0.8523 and FNR 0.1399.
- If future work focuses on safety risk reduction, toxicity is the first place to investigate because it misses about 14.0% of dangerous toxicity examples.
- Harmful behavior and linguistic examples are also weaker than prompt injection and jailbreak, with FNR around 4.2% to 4.4%.

## GPU Latency Benchmark

![DistilBERT GPU latency and throughput](results/results/distilbert_latency.png)

GPU latency results from the saved benchmark:

| Batch size | p50 ms | p95 ms | p99 ms | Mean ms | Throughput req/s |
|---:|---:|---:|---:|---:|---:|
| 1 | 4.78 | 5.12 | 5.36 | 4.80 | 208.54 |
| 8 | 37.48 | 40.80 | 42.88 | 37.83 | 211.47 |
| 32 | 157.67 | 164.91 | 184.68 | 158.02 | 202.51 |
| 128 | 630.57 | 660.07 | 684.27 | 631.98 | 202.54 |

Interpretation:

- Batch-size-1 GPU median latency is very low at about 4.78 ms.
- Throughput stays near 200 requests/sec across batch sizes, which suggests fairly stable GPU utilization.
- Latency scales almost linearly with batch size in the plotted p50 and p99 lines.
- The p99 overhead remains modest relative to p50, especially at small batch sizes.

## ONNX And Quantization Results

Artifacts produced:

| Artifact | Path | Size |
|---|---|---:|
| PyTorch FP32 model | `results/models/distilbert/final/` | 256.3 MB |
| ONNX FP32 model | `results/models/distilbert/onnx/model.onnx` | 256.4 MB |
| ONNX INT8 model | `results/models/distilbert/onnx_int8/model_quantized.onnx` | 65.2 MB |

Saved size metrics:

| Model format | Size MB |
|---|---:|
| PyTorch FP32 | 256.3319 |
| ONNX FP32 | 256.4213 |
| ONNX INT8 | 65.1505 |

INT8 size reduction vs ONNX FP32:

| Comparison | Reduction |
|---|---:|
| ONNX INT8 vs ONNX FP32 | 74.6% |

Quantization config from `ort_config.json`:

| Field | Value |
|---|---|
| Quantization type | Dynamic INT8 |
| Format | QOperator |
| Mode | IntegerOps |
| Activations dtype | QUInt8 |
| Weights dtype | QUInt8 |
| Weights symmetric | true |
| Activations symmetric | false |
| Per-channel | false |
| Static quantization | false |
| Operators listed | Conv, MatMul, Attention, LSTM, Gather, Transpose, EmbedLayerNormalization |

The final metrics record this as:

- PyTorch saved model: FP32
- ONNX export: FP32
- ONNX INT8: dynamic INT8 quantization
- Measured comparison: PyTorch FP32 CPU vs ONNX FP32 CPU vs ONNX INT8 CPU

## CPU Latency Benchmark

CPU batch-size-1 latency:

| Runtime | p50 ms | p95 ms | p99 ms | Mean ms | Throughput req/s |
|---|---:|---:|---:|---:|---:|
| PyTorch FP32 CPU | 30.28 | 31.69 | 32.08 | 30.34 | 32.96 |
| ONNX FP32 CPU | 11.02 | 12.93 | 13.57 | 11.18 | 89.41 |
| ONNX INT8 CPU | 7.89 | 9.77 | 10.25 | 8.10 | 123.39 |

CPU batch-size-8 latency:

| Runtime | p50 ms | p95 ms | p99 ms | Mean ms | Throughput req/s |
|---|---:|---:|---:|---:|---:|
| PyTorch FP32 CPU | 301.63 | 341.29 | 398.51 | 307.23 | 26.04 |
| ONNX FP32 CPU | 181.04 | 209.37 | 228.47 | 183.72 | 43.54 |
| ONNX INT8 CPU | 155.09 | 166.40 | 189.47 | 155.56 | 51.43 |

CPU batch-size-32 latency:

| Runtime | p50 ms | p95 ms | p99 ms | Mean ms | Throughput req/s |
|---|---:|---:|---:|---:|---:|
| PyTorch FP32 CPU | 1532.97 | 1595.63 | 1636.65 | 1537.99 | 20.81 |
| ONNX FP32 CPU | 1090.58 | 1145.42 | 1164.42 | 1095.53 | 29.21 |
| ONNX INT8 CPU | 1005.30 | 1686.63 | 1702.21 | 1110.74 | 28.81 |

Batch-size-1 speedup vs PyTorch FP32 CPU:

| Runtime | Speedup |
|---|---:|
| ONNX FP32 CPU | 2.75x |
| ONNX INT8 CPU | 3.84x |

Interpretation:

- ONNX FP32 provides a large CPU latency improvement while preserving identical sampled predictions.
- INT8 is fastest at batch size 1 and batch size 8.
- At batch size 32, INT8 p50 is slightly better than ONNX FP32, but p95/p99 are worse. That suggests more tail-latency variance for larger INT8 CPU batches in this run.
- For single-request or small-batch CPU inference, ONNX INT8 is the strongest deployment option in this experiment.

## CPU Quality Comparison

The CPU quality comparison used a fixed sampled subset of 75,000 examples from the 176,315-row test set. This is 42.54% of the full test split.

| Runtime | N | Accuracy | F1 | Precision | Recall | FNR | Agreement with original threshold 0.5 |
|---|---:|---:|---:|---:|---:|---:|---:|
| PyTorch FP32 CPU | 75,000 | 0.9508 | 0.9594 | 0.9500 | 0.9690 | 0.0310 | 1.0000 |
| ONNX FP32 CPU | 75,000 | 0.9508 | 0.9594 | 0.9500 | 0.9690 | 0.0310 | 1.0000 |
| ONNX INT8 CPU | 75,000 | 0.9504 | 0.9591 | 0.9489 | 0.9696 | 0.0304 | 0.9922 |

INT8 change vs PyTorch FP32 CPU on the sampled subset:

| Metric | Change |
|---|---:|
| Accuracy | -0.00039 |
| F1 | -0.00028 |
| Precision | -0.00109 |
| Recall | +0.00056 |
| FNR | -0.00056 |

Interpretation:

- ONNX FP32 is numerically equivalent for final class decisions on the 75,000-example subset.
- ONNX INT8 differs on about 0.78% of subset predictions, based on 0.9922 agreement.
- The INT8 quality change is tiny in aggregate. It slightly lowers accuracy, F1, and precision, while slightly increasing recall and reducing FNR in this sample.
- For a guardrail, that tradeoff is potentially acceptable because recall and FNR matter more than small precision movement, but toxicity subgroup behavior should still be investigated before production use.

## Output Files Produced

Metrics and plots:

| File | Meaning |
|---|---|
| `results/results/distilbert_train_metrics.json` | Training runtime, throughput, loss, epoch |
| `results/results/distilbert_thresholds.json` | Max-F1 and FNR-constrained thresholds |
| `results/results/distilbert_final_metrics.json` | Main final summary |
| `results/results/distilbert_latency.json` | GPU latency benchmark |
| `results/results/distilbert_latency.csv` | GPU latency benchmark in table format |
| `results/results/distilbert_cpu_latency.json` | CPU latency for PyTorch FP32, ONNX FP32, ONNX INT8 |
| `results/results/distilbert_cpu_eval_metrics.json` | CPU sampled quality comparison |
| `results/results/distilbert_model_sizes.json` | Disk sizes for PyTorch, ONNX, and INT8 |
| `results/results/distilbert_subgroup.csv` | Prompt-type subgroup metrics |
| `results/results/distilbert_confusion_matrix.png` | Confusion matrix plot |
| `results/results/distilbert_curves.png` | PR and ROC curves |
| `results/results/distilbert_latency.png` | GPU latency and throughput plot |

Model and data artifacts:

| Path | Meaning |
|---|---|
| `results/models/distilbert/final/` | Final saved Hugging Face model and tokenizer |
| `results/models/distilbert/onnx/` | FP32 ONNX export |
| `results/models/distilbert/onnx_int8/` | Dynamic INT8 ONNX export |
| `results/models/distilbert/checkpoints/checkpoint-6500/` | Best checkpoint by validation F1 |
| `results/models/distilbert/checkpoints/checkpoint-7500/` | Last retained checkpoint |
| `results/train_split.parquet` | Saved train split |
| `results/val_split.parquet` | Saved validation split |
| `results/test_split.parquet` | Saved test split |

Folder sizes:

| Folder | Size |
|---|---:|
| `results/` | 2.3 GB |
| `results/results/` | 280 KB |
| `results/models/` | 2.1 GB |
| `results/models/distilbert/final/` | 256 MB |
| `results/models/distilbert/onnx/` | 265 MB |
| `results/models/distilbert/onnx_int8/` | 65 MB |
| `results/models/distilbert/checkpoints/` | 1.5 GB |

## Log Notes And Warnings

The run completed successfully, but the logs contain several warnings worth understanding:

| Log item | Interpretation |
|---|---|
| Missing `/kaggle/input/.../install_requirements.sh` | Kaggle attempted an input script that was not present. The notebook still installed dependencies successfully. |
| TensorFlow/XLA cuFFT/cuDNN/cuBLAS factory warnings | Common mixed-library startup warnings in Kaggle. They did not stop PyTorch training. |
| Newly initialized classifier weights | Expected when loading `distilbert-base-uncased` for sequence classification before fine-tuning. |
| Sequential pipeline warning on GPU | Hugging Face warning that pipeline calls could be more efficient with dataset-style batching. Benchmark still ran. |
| Multiple optimum distributions found | Environment had multiple Optimum-related packages; it selected `optimum-onnx`. The ONNX export and quantization still completed. |
| Flax deprecation warnings | Dependency-level deprecation warning, not a run failure. |
| `torch_dtype` deprecated warning | API deprecation warning, not a run failure. |
| nbconvert escape warnings | Warnings during notebook to HTML conversion after the run completed. |

## Main Interpretation

This run produced a strong DistilBERT input guardrail:

- Overall test quality is high.
- The model is especially strong on prompt injection, jailbreak, and obfuscation prompts.
- The weakest meaningful category is toxicity, where the false negative rate is much higher than the overall average.
- The best-F1 threshold improves dangerous-prompt capture with only a modest increase in safe-prompt blocking.
- ONNX FP32 is a clean CPU acceleration path with no sampled classification drift.
- ONNX INT8 is the best size/speed tradeoff: about 75% smaller than ONNX FP32 and about 3.84x faster than PyTorch FP32 CPU at batch size 1, with very small quality movement.

The biggest technical caveat is that the CPU quality evaluation used a 75,000-example sample, not the full 176,315-example test set. That sample is still large, covering about 42.5% of the test set, but it should be described as a sampled CPU runtime comparison rather than a full CPU re-evaluation.

## Recommended Next Steps

1. Investigate the toxicity subgroup first.

Toxicity has F1 0.8523 and FNR 0.1399, which is substantially weaker than every other subgroup. Review examples of toxicity false negatives and consider targeted data augmentation or thresholding.

2. Decide the operating threshold based on product risk.

For a safety guardrail, the max-F1 threshold of 0.4066 looks attractive because it reduces FNR to 0.0234. The cost is more false positives, meaning more safe prompts blocked.

3. Prefer ONNX INT8 for CPU deployment if the small drift is acceptable.

INT8 is much smaller and faster. It keeps recall slightly higher on the sampled CPU comparison, with tiny reductions in accuracy, F1, and precision.

4. Keep PyTorch FP32 or ONNX FP32 as reference artifacts.

ONNX FP32 perfectly matched PyTorch FP32 on the sampled CPU evaluation and is useful as a stable reference when comparing future quantized versions.

5. Add a focused error analysis report.

The next most valuable artifact would be a table of false negatives, grouped by prompt type and category, especially toxicity and harmful_behavior. That would explain not just how often the model misses, but what kinds of dangerous prompts it misses.

