# Data schema

All CSV files are UTF-8 with BOM where Arabic text is present. The three test-set files contain the same 200 sample IDs and gold sentiment labels. The paired file contains both variants in one row:

- sample_id: stable integer from 1 to 200
- Data: original Saudi-English code-switched text
- transliterated_text: final Arabic-script variant
- Sentiment: original gold sentiment label

The original baseline CSV supplies reference prediction labels and confidence scores for consistency checks. The sample IDs 1–200 refer to sentences. English-span candidates include sentence IDs, original character offsets, spans and normalized lookup keys. Unique English spans are deduplicated case-insensitively. The reviewed workbook is the final consensus mapping; annotations are the independent reviewer files. See the root README and docs/reproducibility.md for provenance and LICENSE.md for attribution/terms.
