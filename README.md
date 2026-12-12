# Lumpy Skin Disease (LSD) Detection: Leakage-Aware Benchmark and DistilRobust-Hybrid

Code, data splits and result files for two studies on automated detection of lumpy skin disease in cattle from photographs:

1. **A Leakage-Aware Benchmark of CNN, Transformer and Lightweight Hybrid Models for Lumpy Skin Disease Detection in Cattle**: notebook `01_data_and_benchmark.ipynb`.
2. **Robust and Lightweight Lumpy Skin Disease Detection in Cattle via Knowledge Distillation, Corruption-Aware Training and Partial Batch-Norm Adaptation**: notebook `02_distilrobust_hybrid.ipynb`.

## Repository structure

```
├── 01_data_and_benchmark.ipynb   data cleaning, splits, 7 benchmark models, robustness, LOSO, explainability, statistics
├── 02_distilrobust_hybrid.ipynb  DistilRobust-Hybrid, AdaBN / partial AdaBN, ablation, final checks, deployment speed
├── splits/                       conventional_split.csv, cross_dataset_split.csv (fixed splits used in both studies)
├── results/                      archived tables, reports and figure
│   ├── paper_A/                  21 benchmark CSVs
│   ├── paper_B/                  15 CSVs and one Grad-CAM figure
│   └── reports/                  3 data cleaning and split reports
├── RECOVERY.md                   provenance of reconstructed outputs
├── LICENSE
├── requirements.txt
├── .gitignore
└── README.md
```

Trained checkpoints of DistilRobust-Hybrid are available from the authors on request.

## Data

The images are **not** redistributed. Download the three public Kaggle datasets and attach them as inputs to the notebooks:

- K. Rimal, *Lumpy skin disease cow images*: https://www.kaggle.com/datasets/kaushalrimal619/lumpy-skin-disease-cow-images
- S. Agarwal, *Cow lumpy disease dataset*: https://www.kaggle.com/datasets/shivamagarwal29/cow-lumpy-disease-dataset
- Warcoder, *Lumpy skin images dataset*: https://www.kaggle.com/datasets/warcoder/lumpy-skin-images-dataset

After perceptual-hash de-duplication and label-conflict removal, 3,363 images remain (1,659 healthy, 1,704 lumpy). The exact image lists of every split are in `splits/`.

## How to run

The notebooks were run on Kaggle with one NVIDIA T4 GPU (PyTorch, timm, scikit-learn).

1. Open a notebook on Kaggle, attach the three datasets, and enable a GPU.
2. Run the setup cells (Sections 1.1-1.3) first. Section 1.3 can restore checkpoints when the required saved outputs are attached.
3. Run the remaining cells in order. Each cell starts with a short description of its purpose, inputs and outputs, and long-running cells skip runs that have already finished.
4. Notebook 02 needs the outputs of notebook 01 (cleaned data, splits and the ViT-Small teacher checkpoints).

DistilRobust-Hybrid was called "Hybrid v3" during development, so its files use the prefix `v3_`.

**Note on reproducibility.** Seeds are fixed (42, 7, 123), but some GPU kernels (for example memory-efficient attention) are non-deterministic, so re-training can give slightly different numbers (typically within about 0.005 F1). The archived tables include rounded values.

## Where the reported results come from

Find the data cleaning and split reports in [reports](results/reports/), the other benchmark files in [paper_A](results/paper_A/) and the DistilRobust-Hybrid files in [paper_B](results/paper_B/). These folders organise the archive. The notebooks write to their own Kaggle working directories.

Nine Paper B CSVs were reconstructed from displayed tables and one figure was extracted from saved notebook output. See [recovery details](RECOVERY.md) for filenames and precision limits.

### Benchmark study (notebook 01)

| Paper item | Notebook section | Result files |
|---|---|---|
| Data cleaning and split sizes | 2.3-2.10 | `duplicate_summary.csv`, `split_integrity_report.json`, `reproducibility_manifest.json` |
| Conventional-split results | 3.1, 3.3, 9.1, 10.1 | `baseline_results_conventional.csv`, `hybrid_results_conventional.csv`, `final_metrics_with_ci.csv`, `multiseed_summary.csv` |
| Leave-one-source-out results | 3.2, 3.4, 8.3, 10.1 | `lodo_results.csv`, `hybrid_lodo_results.csv`, `hybrid_v2_lodo_results.csv`, `multiseed_summary.csv` |
| Robustness (21 corrupted conditions) | 8.1, 8.2, 10.1 | `robustness_v2_results.csv`, `hybrid_v2_robustness_results.csv`, `multiseed_robustness.csv` |
| Statistical tests | 4.1, 4.2, 7.1 | `statistical_comparison.csv`, `lodo_statistical_comparison*.csv`, `baseline_lodo_pairwise_summary.csv` |
| Watermark analysis | 9.1-9.3 | `wm_prevalence.csv`, `wm_occlusion_full.csv`, `wm_breakdown_*.csv` |
| Explanation checks | 6.1, 6.2, 9.1, 9.2 | `xai_sanity_deletion.csv`, `xai_deletion_fair.csv` |

### DistilRobust-Hybrid study (notebook 02)

| Paper item | Notebook part | Result files |
|---|---|---|
| Table I: main comparison and cost | Parts 2, 6, 7, 8 | `v3_summary.csv`, `step17_speed.csv`, `vitcorrupt_summary.csv`, `step18_onnx_speed.csv`, `step19_mobilenet_speed.csv` |
| Table II: screening metrics | Part 2 | `v3_runs.csv` |
| Table III and Fig. 2: AdaBN and depth sweep | Parts 3, 4 | `step14_adabn_summary.csv`, `step15_partial_adabn_summary.csv` |
| Controlled prevalence test | Part 8 | `step19_prevalence_summary.csv` |
| Table IV: ablation and label-smoothing control | Parts 5, 8 | `ablation_summary.csv`, `ls_summary.csv` |
| Significance tests, watermark, faithfulness | Part 6 | `step17_significance.csv`, `step17_watermark.csv`, `step17_deletion.csv` |
| Fig. 3: Grad-CAM examples | Part 6 | `fig_v3_gradcam.png` |
| Decision-threshold study | Part 1 | `step12_threshold_summary.csv` |

## Citation

If you use this code, please cite the corresponding paper(s). Citation details will be added after publication.

## License

Code: MIT License. The datasets keep the licenses of their original Kaggle owners.
