## Paper B result provenance

The nine CSVs listed below were reconstructed from printed tables in the saved Kaggle notebook lsd-researchwork (3).ipynb, cells 38, 40 and 41 (Steps 17–19). They retain displayed precision only. The prevalence table repeats fold names for clarity. NaN denotes an unavailable measurement. Step 17 used seed 42 for the Hybrid v3 watermark analysis. The Grad-CAM PNG is the embedded display from cell 39 (Step 17-FIG). Its resolution may differ from the original saved figure. No models were rerun. These files document the reported outputs and should not be used as full-precision inputs for statistical tests.


- `ls_summary.csv`
- `step17_deletion.csv`
- `step17_significance.csv`
- `step17_speed.csv`
- `step17_watermark.csv`
- `step18_onnx_speed.csv`
- `step19_mobilenet_speed.csv`
- `step19_prevalence_summary.csv`
- `vitcorrupt_summary.csv`

Step 18 rounded its ONNX speed table to three decimal places before saving and printing. The reconstructed table preserves that precision. The figure is stored as `results/paper_B/fig_v3_gradcam.png`.
