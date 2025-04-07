# Reproducibility Plan 

## Experiments
### Comparisons
- [ ] GIBO ("Gradient Information with Bayesian Optimsation")- Local Bayesian Optimisation by minimisation of trace of posterior covariance and expected gradient for update.
- [ ] ARS - ("Augmented Random Search") - Gradient estimation via finite differences with random perturbation.
- [ ] TuRBO ("Trust Region Bayesian Optimsation") - Uses multiple GP surrogates to dynamically model function and search global space by local evaluation.

## Original Experiment Parameters
- $10$ Starting points sampled from Sobol sequence
- Samples per iteration $M = 1$ 
### Latin Hypercube
- Dimensions $d \in {25, 50, 100}$
- Function valuations $500$ 
### MuJoCo
- RL maximisation task.
- CartPole-v1 (4 parameters)
- Swimmer-v1 (16 parameters)
- Hopper-v1 (33 parameters)
### Ablation Study
- Evaluate $p_* \in {50\%, 85\%, 95\%}$ 
- Evaluate $\delta \in {10^{-4}, 10^{-2}}$
## Added Experiments
- Kernel ablation (Matern)
- Exact vs Approximate Acquistion
	- Numerically compute the exact acquisition rather than an upper-bound.
- Sensitivity Analysis on Hyper parameters
	- Step Size ($\delta$)
	- Descent Probability threshold $(p_*)$
	- Adaptive Hyper parameters - adjust parameters based on posterior estimations.
- Additional baseline (Probabilistic Line Search)
- Functions with multiple local minima.
## Milestone Dates
- [ ] Access Repository (14 Apr)
- [ ] Set up code for local machine (21 Apr)
- [ ] Run authors code and reproduce outlined experiments (19 May)
	- [ ] Latin Hypercube
	- [ ] MuJoCo
- [ ] Perform additional experiments (16 June)
	- [ ] Kernel Ablation
	- [ ] Sensitivity analysis of hyper parameters
	- [ ] Probablistic Line Search
- [ ] Create Report (30 June)
## Initial Critics 

The authors of the paper propose a local optimisation scheme in which a Gaussian Process is used to evaluate the derivative of an unobservable function, given noisy evaluations of the functions. The novel contribution of this work is weighted confidence evaluation of the expected gradient to maximise the probability of descent. This work shows promising results on a range of synthetic and real world tasks compared to three baseline optimisation techniques. 

Although this work offers a principled method to iteratively explore local optima, it introduces two hyper-parameters for the optimisation process, a confidence threshold, and a step size. It is expected that in functions of different behaviour, these settings could be process dependent, and the work does not explore the optimal setting of these parameters given a function type. 

Additionally, the baseline experiments involve sampling from an RBF for the black-box function. The authors of the paper do not state which Kernel they used for their local optimisation, but examining the codes indicates they used an RBF kernel for this process, which may have given their method a strong prior over the ground truth function, potentially inflating their performance metrics.  

# Introduction
Given an unknown function the gradient for the observed outputs cannot be directly evaluated. An alternative method is to model the outputs using functions drawn from a Gaussian process and compute the gradient of the pseudo-functions. Using bayesian optimisation the function can be explored by learning about the gradient at specific locations and using this to navigate the objective.

# Preliminaries
$$
\begin{equation}
\text{given } \mathbf{x}_0 \in D, 
\text{ find } \mathbf{x}^* = \arg \min_{\mathbf{x} \in D (x_0)}f(\mathbf{x})
\end{equation}
$$
Terms
$$
\begin{align}
&f: D \rightarrow \mathbb{R} &&\text{Black box function}
\\
&\mathbf{x}_0 &&\text{Starting point}
\\
&D(\mathbf{x}_0) &&\text{Local domain of } \mathbf{x}_0
\\
&y = f(\mathbf{x}) + \epsilon && \text{Noisy function evaluation}
\\
&\epsilon \sim \mathcal{N}(0, \sigma^2) && \text{Noise sampled from normal dist.}
\end{align}
$$
1. Gradient cannot be evaluated from function.
2. Noisy function evaluation, with noise distributed according to normal.
3. Objective querying is expensive

# Maximising probability of descent

We can say the directional derivative of the objective $f$ with respect to a unit $\mathbf{v}$ at point $\mathbf{x}$: 

$$ \nabla_\mathbf{v}f(\mathbf{x}) = \mathbf{v}^\text{T}\nabla f(\mathbf{x}),$$
> [!Note]
The directional gradient $\nabla_\mathbf{v} f(\mathbf{x})$ will be maximised for the unit vector $\mathbf{v}$ that aligns with the vector of partial gradients $\nabla f(\mathbf{x})$.
> $$
\begin{align}
\nabla f(\mathbf{x}) = \pmatrix{3 \\ 4}
, \hspace{1cm} \mathbf{v}_\max=\frac{1}{\sqrt{7}}\pmatrix{3 \\
4}
, \hspace{1cm} \mathbf{v}_\min=-\frac{1}{\sqrt{7}}\pmatrix{3 \\ 4}
\end{align}
$$


We consider that the gradient is sampled with noise from a multivariate normal distribution. Therefore:
$$
p(\nabla_{\mathbf{v}} f(\mathbf{x}) \mid \mathbf{x}, \mathbf{v}) = \mathcal{N}(\mathbf{v}^\top \boldsymbol{\mu}_{\mathbf{x}}, \mathbf{v}^\top \boldsymbol{\Sigma}_{\mathbf{x}} \mathbf{v}),
$$

**Definition 3.1** Descent probability and most probable descent direction. *Given a unit vector* $\mathbf{v}$ , *the descent probability of the direction* $\mathbf{v}$ at the location $\mathbf{x}$ is given by:
$$
\Pr(\nabla_{\mathbf{v}} f(\mathbf{x}) < 0 \mid \mathbf{x}, \mathbf{v}) = \Phi\left( -\frac{\mathbf{v}^\top \boldsymbol{\mu}_{\mathbf{x}}}{\sqrt{\mathbf{v}^\top \boldsymbol{\Sigma}_{\mathbf{x}} \mathbf{v}}} \right),
$$

Given that the CDF monotonically increases, finding $\mathbf{v}^*$ requires finding:

$$\arg \max_\mathbf{v} \Pr(\nabla_{\mathbf{v}} f(\mathbf{x}) < 0 \mid \mathbf{x}, \mathbf{v})$$
Where the maximiser is given by:
$$\mathbf{v}^* = -\Sigma^{-1} \mathbf{u_x}$$
Essentially this states that the precision weighted mean vector is the most probable descent direction. This forms an internal BayesOpt loop, whereby X is updated iteratively: $\mathbf{x} = \mathbf{x} + \delta \mathbf{v}^*$. 

To terminate the internal descent the CDF is computed and a threshold value compared $p_*$.

# Acquisition Function via Look Ahead Maximum Descent Probability

$$ \begin{align}
a_0(\mathbf{Z}) &= \mathbb{E}_{y|\mathbf{Z}}[\arg \max_\mathbf{v} \Pr(\nabla_{\mathbf{v}} f(\mathbf{x}) < 0 \mid \mathbf{x}, \mathbf{v})]
\\
&= \mathbb{E}_{y|\mathbf{Z}}\left[\Phi ( \sqrt{\mu_{x|\mathbf{Z}}^{\text{T}}\Sigma^{-1}_{x|\mathbf{Z}}\mu_{x|\mathbf{Z}}})\right]
\end{align}
$$

Is challenging to solve in closed form, thus the CDF and root are discarded to give an upper bound by Jensen's inequality. By considering that the expected gain in information about the gradient can be derived purely from the covariance and conditioning on prior observations the formula is derived:
$$\alpha(\mathbf{Z}) = \mu_\mathbf{x}^\text{T}\Sigma_\mathbf{x|Z}^{-1}\mu_\mathbf{x} + \text{tr}(\mathbf{A}^\text{T}\Sigma_\mathbf{x|Z}^{-1}\mathbf{A})$$
Where 

$$
\begin{align}
&\mathbf{LL}^\text{T} &&= \Sigma_Z
\\
&\mathbf{A} &&= \Sigma_\mathbf{xZ}\mathbf{L^{\text{-T}}}
\end{align}
$$
# Full Loop
## Inner Loop
1. With current evaluations compute gradient of most probable descent.
2. Move in direction of most probable descent by a given step size.
3. Repeat until confidence in descent is less than threshold.
## Outer Loop
1. Evaluate points according to acquisition function, which says (I want to maximise the sampling of points which reduce my uncertainty in my current gradient estimate).
2. Repeat Inner Loop.
