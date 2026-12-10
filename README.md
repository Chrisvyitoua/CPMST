# CPMST

Code and results for **Concept-Prompted Masked Style Transfer: Colour Disparity Governs the Partial-Convolution Advantage** 

<p align="center">
  <img src="figs/fig_qualitative.png" width="100%">
</p>

## Files

```
CPMST_Benchmark.ipynb   Full pipeline: SAM 3 masks, both stylisers, metrics, tables, figures.
final_results.csv       One row per image–style pair: 97 images × 11 styles = 1,067 rows.
results_summary.txt     Section 4.2 statistics and Tables of the paper
benchmark_plan.json     Images sampled, with their prompts (3 are excluded, leaving 97)
figs/                   fig_qualitative.png (Figure 1), fig_scatter.png (Figure 2), fig_maskbug.png (Figure 3)
```

## Run

1. Get access to [SAM 3](https://huggingface.co/facebook/sam3) and save your Hugging Face token as a Kaggle secret named `HF`.
2. Open the notebook on Kaggle with a T4 GPU, internet on, and the dataset `awsaf49/coco-2017-dataset`.
3. Run the install cells, restart the kernel, then run the rest in order (about 140 minutes).

## Licence

MIT
