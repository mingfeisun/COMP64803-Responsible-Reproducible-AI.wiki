# Paper Summary

**Title**: RoPINN: Region Optimized Physics-Informed Neural Networks  
**Authors**: Haixu Wu, Huakun Luo, Yuezhou Ma, Jianmin Wang, Mingsheng Long  
**Link**: [arXiv 2405.14369](https://arxiv.org/abs/2405.14369)  
**Conference**: NeurIPS 2024 

RoPINN introduces a new paradigm for training physics-informed neural networks (PINNs) by optimising not just on individual points but over small regions of the domain. This approach theoretically reduces generalisation error and improves performance on PDEs. RoPINN is implemented using Monte Carlo sampling with a trust region calibration strategy and is benchmarked across 19 tasks.

# Reproducibility Plan

## Goal
Reproduce and compare results between RoPINN and traditional point-based PINNs for two selected tasks:
- `1D-Reaction` PDE
- `1D-Wave` PDE

###  Experiments To Run
Use provided bash scripts from the official repo (https://github.com/thuml/RoPINN/tree/main):

```bash
bash scripts/1d_reaction_point.sh    # Baseline PINN
bash scripts/1d_reaction_region.sh   # RoPINN

bash scripts/1d_wave_point.sh        # Baseline PINN
bash scripts/1d_wave_region.sh       # RoPINN 
```


### Metrics to compare
- Final relative MAE and MSE
- Training loss curves
- Convergence rate (iterations to low error)
- Time per 100 iterations

### Optional Extension (if time allows)
Try different backbones to measure against such as FLS, KAN, PINNsFormer.

# Timeline

**by April 20**: Environment setup + test 1D-Reaction baseline and RoPINN

**by April 27**: Run and compare 1D-Wave results

**by end of May**: Analysis, visualisations

**by end of June**: Report writing
