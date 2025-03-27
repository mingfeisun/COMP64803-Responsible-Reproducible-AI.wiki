- link to the paper: [Physics-Informed Variational State-Space Gaussian Processes](https://proceedings.neurips.cc/paper_files/paper/2024/hash/b2913cff905a649c5bda3ce2cd19088c-Abstract-Conference.html)
- link to the code: [Physics-Informed Variational State-Space Gaussian Processes](https://github.com/ohamelijnck/physs_gp)
- linke to the baseline code: [AutoIP: A United Framework to Integrate Physics into Gaussian Processes](https://github.com/long-da/A-United-Framework-to-Integrate-Physics-into-Gaussian-Processes)

### experiments to reproduce

Table 1

- datasets/problem: non-linear damped pendulum with complete form of differential equation
- models:
    - Auto-IP without whitening
    - Auto-IP with whitening
    - PHYSS-GP
- controlled hyperparameters:
    - number of collocation points = 10, 100, 500, 1000
    - lengthscale = 1.0
    - learning rate = 0.01
    - number of epochs = 1000
    - warm up period for noise = 400
- hyperparameters to tune
    - choice of kernel
- metrics with standard deviation:
    - time
    - RMSE
    - NLPD

Table 3, Fig 3

- datasets/problem: diffussion-reaction system
- controlled hyperparameters:
    - initial lengthscale = 0.1
- hyperparameters to tune:
    - choice of kernel
    - learning rate (including warm up using natural gradient learning rate)
    - collocation points (and number of spatial inducing points)
- models:
    - Auto-IP
    - PHYSS-EKS
    - PHYSS-SVGP
    - PHYSS-SVGP_H
- metrics with standard deviation:
    - time
    - RMSE
    - NLPD

### experiments to add

- AutoIP and PHYSS-GP on non-linear pendulum problem with incomplete form of differential equation
- real dataset on PDE with unknown source function

### milestones

- [ ] navigate the PHYSS code and get models working, contact the author if any difficulty
- [ ] for each of the experiment to reproduce
    - [ ] hyperparameter tuning for baselines
    - [ ] reproduce the results
- [ ] get access to a suitable dataset for a problem with unknowning governing PDE
- [ ] run new experiments
- [ ] write the report

### initial review of the paper

The papar proposed a state-space Gaussian process that can incorporate physics (inductive bias in the form of differential equations) when modelling temporal and spatial data. The state-space representation results in a linear complexity in temporal dimension and the use of spatial inducing points further reduces the cubic spatial computational costs to linear, making the model a practical tool for problems that are structured in time and space.

The paper provided thorough description of the methods, adequate theoritical analysis and experiments on different synthetic and real datasets. However, the reproducibility of results could be further improved by considering the following points.

1. Robustness of the models is not shown. The standard deviations of metrics could be added in figures for this purpose.
2. AutoIP is used as a baseline while the choice of RBF kernel for AutoIP and matern kernel for PHYSS is not justified. It is not clear if the proposed model outperforms with a better choice of kernel. Since AutoIP could use any differentiable and stationary kernel, matern kernels could be implemented for AutoIP and compare the performance of both models with the same kernel.