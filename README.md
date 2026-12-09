# EvidenceVote: Cross-Publisher Indonesian Clickbait Detection

Official implementation, partition indices, evaluation artifacts, and reproducible table/figure generation pipeline for **EvidenceVote** (*Evidence constrained probabilistic voting for cross publisher Indonesian clickbait detection*).

## Repository Structure

```text
├── README.md
├── requirements.txt
├── config/
│   └── experiment_config.json                       # Experimental protocol, seeds, model checkpoints & search grids
├── data/
│   ├── cleaned/
│   │   └── click_id_cleaned_14954.csv               # Cleaned 14,954-headline CLICK-ID corpus (SHA-256 verified)
│   └── partitions/
│       ├── deduplicated_record_ids.csv              # 14,954 deduplicated record IDs, labels, and publisher sets
│       └── lopo_and_indomain_partitions.csv.gz      # Exact B/C/F/V/T partition matrix across 65 primary folds
├── notebooks/
│   └── evidencevote_pipeline_and_evaluation.ipynb   # Unified notebook (Part 1: Full Training | Part 2: Excel -> CSV & PNG)
├── artifacts/
│   ├── evidencevote_training_results.xlsx           # Multi-sheet training & evaluation workbook (single source of truth)
│   ├── selected_fusion_configs.json                 # Source-validation-selected hyperparameters (k, kappa, lambda, n_min)
│   └── runtime_latency_profile.json                 # Stage durations and per-headline inference latency (ms)
├── logs/
│   ├── training_execution.log                       # Chronological training & evaluation execution log
│   └── leakage_and_integrity_audit.json             # Automated dataset, partition, and mathematical invariant checks
└── outputs/
    ├── tables/                                      # 14 aggregated evaluation tables (.csv)
    └── figures/                                     # 11 publication-grade 600-DPI figures (.png)
```

## Quick Reproduction of Tables and Figures

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `notebooks/evidencevote_pipeline_and_evaluation.ipynb` and run **Part 2** (Cells 6–12). Part 2 loads `artifacts/evidencevote_training_results.xlsx` directly to regenerate all 14 CSV tables in `outputs/tables/` and all 11 600-DPI PNG figures in `outputs/figures/`.


