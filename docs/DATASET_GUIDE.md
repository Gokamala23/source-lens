# Evaluation dataset guide

Evaluation quality depends on pair construction and source separation, not only on the scoring code. The repository's bundled 370-row synthetic dataset is intended for smoke checks and must not be presented as evidence of production performance.

## Pair labels

Evaluation rows represent a source/candidate pair and a binary label used for threshold metrics. Keep the label definition stable across a dataset version. Record how positive and negative pairs were created, how quotations and citations were handled, and whether any transformations were applied to candidates.

## Split by source

`scripts/evaluate.py` normalizes source text, hashes it, and assigns whole source groups to calibration or test partitions. Do not replace this with a row-level random split: variants of the same source in both partitions inflate metrics. The evaluator reports leakage so accidental overlap is visible.

## Dataset documentation

For every non-synthetic benchmark, document:

- provenance, license, and permission to process the texts;
- language, domain, time range, and document-length distribution;
- pair-generation procedure and label instructions;
- duplicate handling, transformations, and known ambiguities;
- split seed, group definition, and dataset version;
- privacy controls and retention schedule.

Avoid committing private source documents. Prefer a versioned manifest containing stable IDs and labels where text access is restricted.

## Interpreting results

Report precision, recall, F1, and the chosen threshold alongside dataset counts and limitations. A score threshold is a review policy, not a calibrated probability of misconduct. Compare model variants on the same source-group split and inspect errors before making quality claims. See [EVALUATION.md](EVALUATION.md) and [MODEL_CARD.md](../MODEL_CARD.md).
