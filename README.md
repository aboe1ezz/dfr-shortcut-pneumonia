Course project · Selected Topics in AI · Youssef Aboelezz

Pneumonia X-ray models can learn **shortcuts**: easy cues that match the label instead of the disease. **Deep Feature Reweighting (DFR)** fixes this by retraining only the model's last layer, and is usually judged by accuracy alone. We test whether DFR actually makes the model **stop using** the shortcut.


- **Data:** PneumoniaMNIST (pediatric chest X-rays, 224 × 224).
- **Shortcut:** a white square in the corner, on 95% of pneumonia and 5% of normal training X-rays; random in testing.
- **Model:** one ResNet-18 (ERM), then DFR on its last layer (10, 25 or all images per group, 5 runs each).
- **Main measure:** a marker on/off test: how much the pneumonia probability rises when the square is added (0 = ignored). Also SHAP and last-layer weights.

## Results

| Model | AUC when square misleads | Clean-test AUC | Marker on/off effect |
| --- | --- | --- | --- |
| ERM | 0.831 | 0.990 | +0.208 |
| DFR (all) | **0.972** | 0.989 | **+0.036** |

- DFR fixed accuracy and cut the shortcut's effect by **83%**, but not to zero (p = 2.6 × 10⁻²²).
- SHAP and the last-layer weights looked clean; only the on/off test caught the remaining reliance.

![Reliance](figures/fig_reliance.png)

## How to run

Open `notebooks/DFR_One_Model_Pneumonia.ipynb` on Kaggle (GPU T4, Internet on) or Colab (T4 GPU) and run all cells (about 15 minutes). The dataset downloads automatically.

## References

1. Kirichenko et al. (2023). Last layer re-training is sufficient for robustness to spurious correlations. *ICLR*. [arXiv:2204.02937](https://arxiv.org/abs/2204.02937)
2. Le et al. (2023). Is last layer re-training truly sufficient for robustness to spurious correlations? [arXiv:2308.00473](https://arxiv.org/abs/2308.00473)
3. Yang et al. (2023). MedMNIST v2. *Scientific Data, 10*, 41. [doi:10.1038/s41597-022-01721-8](https://doi.org/10.1038/s41597-022-01721-8)
