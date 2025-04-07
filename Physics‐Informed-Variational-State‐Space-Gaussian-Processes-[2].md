## General

Paper: https://arxiv.org/abs/2409.13876

Code: https://github.com/ohamelijnck/physs_gp/tree/main

## Reproducibility Plan

1. Install python package from paper code.
2. Install python package for baseline (https://github.com/long-da/A-United-Framework-to-Integrate-Physics-into-Gaussian-Processes).
3. Reproduce experiment 1.
4. Re-run experiments with varied initial hyper-parameters (length scale, observation noise).

If time allows, re-implement paper code in GPJax (https://docs.jaxgaussianprocesses.com/)

### Milestones Dates

1. Complete steps 1-2 by 05/05/2025.
2. Complete steps 3-4 by 26/05/2025.

## Initial critique

### Paper

The mathematical notation changes between sections and is sometimes introduced in equations before being defined in the text, which makes the content harder to follow. In a few instances, explanations are also overly reductive.

### Code

A custom package was written to construct Gaussian Processes and perform variational inference. However, using established GP libraries—such as GPJax or GPyTorch—would make the codebase more maintainable and robust in the long term.

