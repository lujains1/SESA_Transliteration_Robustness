# Reproducibility notes

## Dataset

The final test set contains 200 original sentences and 200 corresponding transliterated sentences, aligned by sample ID (1–200). Extraction identifies 261 English span occurrences, corresponding to 202 unique English spans. Human validation accepted 171 initial transliterations and corrected 31.

The extraction notebook regenerates the English spans and their character offsets. The final reviewed workbook provides the approved transliterations, and the evaluation notebook applies these forms by recorded offsets, preserving the surrounding original text and sentiment labels.

## Model evaluation and statistical analysis

The original reference prediction labels and confidence scores are retained in the baseline input, which was reconstructed from the saved prediction export. The reference results are based on the saved evaluation labels aligned with the final reviewed dataset, with label consistency confirmed by the research team. This label-based reference is sufficient to reproduce the reported classification metrics and paired bootstrap intervals; it does not claim a new full model-inference run. For fresh prediction probabilities, run notebook 03 before notebook 04.

The models are evaluated without fine-tuning, using identical inference settings for the original and transliterated conditions within each model. Model-specific label mappings are taken from the model configuration. The saved inference settings are provided in reference_results/evaluation/reference_inference_settings.json. Exact historical checkpoint revision hashes were not recorded; the inference code records available revisions and checks consistency with the original baseline.

## Verification

| Component | Verification |
|---|---|
| English span extraction | 200 test examples; 261 occurrences; 202 unique spans. |
| Human validation | 196 agreements out of 202 (97.03%); Cohen's kappa = 0.8584; 171 accepted and 31 corrected. |
| Paired data | 200 aligned sentences; 261 replacements; original gold labels retained. |
| Evaluation metrics | Reference label-based classification metrics reproduce the reported values. |
| Paired bootstrap | All 17 estimates and confidence intervals reproduced from reference prediction labels within floating-point precision (10,000 iterations; seed 42). |


See the root README for setup and execution instructions. Fresh analyses are written to results/; reference_results/ is preserved for comparison.
