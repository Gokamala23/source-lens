# Model benchmark guide

The benchmark runner compares the deterministic lexical baseline with optional semantic encoders on the same pair manifest. Semantic packages are optional; install them with `python -m pip install -e ".[semantic,dev]"` before selecting a transformer model.

## Run a benchmark

```bash
python scripts/benchmark_models.py dataset_new.csv --output reports/model_comparison.json
```

Use `python scripts/benchmark_models.py --help` to see the available model and output options. The CI smoke run writes a comparison report for the bundled dataset. Model downloads may require network access and can make runs slower than the lexical baseline.

## Make comparisons reproducible

Record the dataset version, source-group split, model identifiers, package versions, device, and command alongside exported results. Compare models on identical examples and thresholds. Keep the split grouped by normalized source hash so near-duplicate source material cannot appear in both partitions.

## Read results carefully

Benchmark metrics measure agreement with the supplied labels on that dataset. They do not show that the score is calibrated, generalizes to another domain, or identifies misconduct. Inspect false positives and false negatives, especially quotations, citations, boilerplate, and short documents. Treat a semantic model as a candidate only when it improves a documented use case without hiding evidence or increasing operational risk.

See [MODEL_BENCHMARK.md](MODEL_BENCHMARK.md) for the current comparison and [DATASET_GUIDE.md](DATASET_GUIDE.md) for dataset requirements.
