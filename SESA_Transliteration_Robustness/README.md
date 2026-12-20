# Same Word, Different Script

**Robustness of Arabic and Multilingual Sentiment Models to Arabic-Script English in Saudi–English Code-Switching**

This repository contains the data, four notebooks, and reference results for a paired robustness study using the official 200-example SESA-CSD test split. Embedded English spans are rewritten phonetically in Arabic script; the surrounding original text, sample IDs, and gold sentiment labels are retained. Two pretrained classifiers are evaluated without training or fine-tuning.

## Experiment

| Item | Value |
|---|---|
| Paired test examples | 200 |
| English span occurrences | 261 |
| Unique English spans | 202 |
| Initial transliterations accepted / corrected | 171 / 31 |
| Corrected span occurrences | 45 |
| Independent reviewer agreement | 196/202 (97.03%) |
| Cohen's kappa | 0.8584 (0.86 rounded) |
| Models | XLM-T; CAMeLBERT-DA |
| Inference | Batch size 32, maximum length 512, identity preprocessing, model-specific label mappings |
| Uncertainty | Paired bootstrap, 10,000 resamples, seed 42, 95% percentile intervals |

![Methodology overview](figures/methodology.png)

## Repository organization

| Path | Purpose |
|---|---|
| `data/SESA_CSD_original_test.csv` | Original 200 examples with gold labels and stable IDs. |
| `data/SESA_CSD_transliterated_test.csv` | Final 200 Arabic-script versions with unchanged gold labels. |
| `data/SESA_CSD_final_transliterated_test.csv` | Full paired data: sample_id, Data, transliterated_text, Sentiment. |
| `data/SESA_CSD_original_baseline_predictions.csv` | Original reference prediction labels and confidence scores. |
| `data/SESA_english_span_candidates.csv`, `SESA_unique_english_spans.csv` | 261 extracted occurrences with offsets and 202 deduplicated spans. |
| `data/SESA_CSD_transliteration_reviewed.xlsx`, `SESA_final_approved_mapping.csv` | Final human-reviewed mapping, conventions, and approved forms. |
| `data/annotations/` | Two independent reviewer files (decisions before disagreement resolution). |
| `data/SESA_replacement_audit.csv` | Replaced spans, offsets, and approved forms. |
| `notebooks/` | Four focused, runnable Python notebooks. |
| `reference_results/` | Reference prediction labels, evaluation tables, plots, statistical outputs, and model settings. |
| `docs/` | Transliteration generation details, validation conventions and reproducibility notes. |

Sample IDs 1–200 identify sentence pairs. A sentence can contain multiple English spans; across the 200 sentences there are 261 span occurrences and 202 distinct English spans. The supplied reviewed workbook uses the canonical input filename expected by the notebook. Reviewer workbooks retain their decisions, but incidental Office author metadata was removed from publication copies.

## Reproduce the experiment

From the repository root, use Python 3.12 or 3.13 in a clean environment:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

For full model inference, install the additional packages:

```bash
pip install -r requirements-inference.txt
```

A GPU is recommended for inference. Hugging Face model downloads require Internet access. Install the PyTorch build suitable for your GPU/CUDA environment if necessary. The recorded inference environment used torch 2.11.0+cu130 and transformers 5.20.2. The recorded bootstrap environment used NumPy 2.1.3 and pandas 2.3.3. Other requirements are documented in the requirements files.

Run the notebooks in order (all cells):

1. **01_english_span_extraction.ipynb** — reconstruct the extraction CSVs from original test text.
2. **02_human_validation_agreement.ipynb** — compute reviewer agreement, Cohen's kappa and final correction counts.
3. **03_transliteration_evaluation.ipynb** — apply the approved mapping, save the final paired data, run both models on both variants, verify original prediction labels against the reference baseline, and compute evaluation metrics, per-class results and prediction transition tables.
4. **04_paired_bootstrap.ipynb** — estimate uncertainty for the performance metrics, drops, flip rates and between-model differences. The notebook uses fresh inference outputs if available; otherwise it uses the documented label-only reference predictions.

The notebooks can run from the repository root or the notebooks folder. Outputs are written to `data/` for regenerated data and `results/` for newly generated analyses. The `reference_results/` directory is kept separate and is not overwritten by a rerun.

### CPU-only review

Run notebooks 01, 02 and 04, or inspect the existing CSVs and figures in reference_results. Notebook 03 requires model downloads to execute its inference section. The data construction section can be run independently without PyTorch.

## Reference results

| Model | Original accuracy | Transliterated accuracy | Original Macro-F1 | Transliterated Macro-F1 | Prediction flip rate |
|---|---:|---:|---:|---:|---:|
| XLM-T | 87.50% | 71.00% | 87.62% | 69.73% | 26.50% |
| CAMeLBERT-DA | 50.50% | 50.50% | 52.64% | 47.63% | 28.00% |

The reference tables and confidence intervals are computed from the saved prediction labels aligned with the final paired dataset. For fresh model predictions and confidence scores, run notebook 03, followed by notebook 04. See [reproducibility notes](docs/reproducibility.md).

## Source and attribution

The original SESA-CSD data is credited to Samaher Alghamdi, Paul Rayson, and Reem Alotibi (2026): [original repository](https://github.com/samaherSG/SESA-CSD) and [paper](https://aclanthology.org/2026.abjadnlp-1.30/). The original dataset was derived from ArE-CSTD (SDAIA). The original and adapted datasets are distributed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), with attribution, noncommercial and share-alike conditions. See [data license notice](data/LICENSE.md).

