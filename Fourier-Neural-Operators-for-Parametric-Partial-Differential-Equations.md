Paper: https://openreview.net/pdf?id=c8P9NQVtmnO

Code: https://github.com/neuraloperator/neuraloperator

I will reproduce the numerical experiments in section 5 on Burger's Equation, Darcy Flow, and Navier-Stokes and understand how they implemented the theory of the paper in the code.

This paper introduces a new neural network architecture, called the Fourier Neural Operator (FNOs), designed to solve PDEs over any parameters of the PDE. The key difference is that rather than the standard MLP layer, they add on a discrete fourier transform, linear transformation, and then inverse fourier transforms whose result is added to the normal weighted sum of each layer, followed by the usual activation functions. They show strong results, passing almost all other deep learning methods when it was originally introduced in 2021, when FNOs are applied to fuild flow problems. They are especially impressive in the turbulent regime, which is notoriously difficult for most other methods to handle.

The paper provides the theoretical foundations of FNOs, but they do not go into detail on how the actual computable algorithm they use works, and do not even provide the source code in the paper. The current code base includes the up to date FNO implementation, which I wish to study and reproduce the experiements to better understand their methodology and the potential power of FNOs.

Milestones:
April 30th: Get the code running and try to run their experiments.
May 31th: Understand exactly how the code works and how it matches to the paper, and compare results.
June 30th: Finish the reproducibility report.