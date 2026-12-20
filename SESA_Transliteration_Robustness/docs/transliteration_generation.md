# Transliteration generation and human validation

## Generation

The initial phonetic Arabic-script representations were generated using GPT-6. GPT was used for candidate generation only; the human-reviewed mapping was applied to the 261 span occurrences.

The main instruction from the original Arabic prompt is summarized as follows:

> حوّل الكلمات والعبارات الإنجليزية المستخرجة من مجموعة الاختبار SESA-CSD إلى نسخ transliterated مكتوبة بالأحرف العربية، بحيث تحافظ على نطقها الأصلي دون ترجمتها إلى العربية.

English rendering:

> Convert the English words and phrases extracted from the SESA-CSD test set into Arabic-script transliterations, preserving their original pronunciation without translating them into Arabic.


## Transliteration conventions

During human validation, conventions were adopted to approximate the intended pronunciation in Arabic script, preserve the English lexical content and improve consistency across repeated words. These are practical orthographic conventions rather than a strict phonetic transcription system.

| Convention | Description | Verified examples |
|---|---|---|
| Spelling consistency | Use consistent forms for repeated words, permitting context-dependent pronunciation variation. | meeting → ميتنق; project → بروجكت |
| Hard g and soft g/j | Approximate /ɡ/ and /dʒ/ with ق and ج, respectively, in the adopted Saudi context. | great → قريت; gym → جيم |
| -ing endings | Approximate the ending using نق. | shopping → شوبنق; amazing → أميزنق |
| th | Use ذ for voiced /ð/ and ث for voiceless /θ/. | this → ذس; thinking → ثنكنق |
| p and v | Approximate /p/ and /v/ using ب and ف. | laptop → لابتوب; movie → موفي |
| ch | Choose the representation based on actual pronunciation. | watch → واتش; tech → تك |
| Vowel representation | Approximate English vowels with Arabic letters and hamza forms. | in → إن; on → أون; out → آوت |
| Context-dependent pronunciation | Permit alternatives when the pronunciation depends on the surrounding words. | the project → ذا بروجكت; the end → ذي إند |
| Word boundaries | Preserve word order, allowing flexibility for compounds and abbreviations. | workout → وورك آوت; PM → بي إم |

The finalized mapping is in data/SESA_final_approved_mapping.csv and the detailed workbook. Approximation is necessary because English and Arabic phoneme inventories and writing conventions are not identical. The conventions were adopted during review, not claimed to be strict rules imposed before initial candidate generation.

## Agreement

Two independent reviewers assessed the 202 unique spans as correct or requiring correction. Cohen's kappa measures agreement on these decisions, and is calculated before disagreements were resolved. The final acceptance and correction totals are measured after resolution and consistency checks.

- Agreements: 196/202 (97.03%)
- Disagreements: 6
- Cohen's kappa: 0.8584
- Accepted as generated: 171 (84.65%)
- Corrected: 31 (15.35%)
