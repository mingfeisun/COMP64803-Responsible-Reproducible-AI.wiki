* Link to the paper: https://proceedings.neurips.cc/paper/2021/file/97785e0500ad16c18574c64189ccf4b4-Paper.pdf
* Link to the code: https://github.com/edfong/conformal_bayes

# Experiments to reproduce
1. Sparse Regression
> Dataset: Diabetes dataset (n=442 subjects)

> Model: Bayesian sparse linear regression with Laplace priors

> Comparison: Two settings - well-specified prior (c=1) and misspecified prior (c=0.02)

> Evaluation - Coverage rates and interval lengths compared across: 
> Bayesian credible intervals
> Conformal Bayes (CB)
> Split conformal prediction
> Full conformal prediction

> Implementation: MCMC in PyMC3, conformal computation in JAX

2. Sparse Classification
> Dataset: Wisconsin breast cancer dataset (n=569)

> Model: Bayesian logistic regression with Laplace priors

>Evaluation: Similar comparisons across methods

> Finding: Bayesian intervals over-covered substantially, which CB corrected

3. Hierarchical Model
> Dataset: Simulated data with 5 groups and 10 elements per group

> Settings:
> * Well-specified: Homoscedastic noise between groups

> * Misspecified: Heteroscedastic noise between groups

> Model: Hierarchical Bayesian model with varying intercepts and slopes

> Evaluation: Group-wise coverage and interval lengths

# Experiments to Add
## Different Model Types
* Apply the method to more complex Bayesian models: 
* Gaussian Process regression
* Bayesian Neural Networks
* Bayesian Additive Regression Trees (BART)
* Mixture models
Test if the "add-one-in" importance sampling remains stable for these more complex models

## Multi-label Classification
* Extend the approach to multi-label classification problems
* Analyse set prediction efficiency (size of prediction sets)

## Active Learning Integration
* Use conformal Bayesian intervals to guide acquisition functions in active learning
* Compare exploration strategies based on standard Bayesian uncertainty vs. conformal intervals

# Milestones
## Foundation Phase
* Milestone 1: Complete comprehensive literature review on conformal prediction and Bayesian inference
* Milestone 2: Develop theoretical understanding of key concepts (conformal inference, importance sampling, hierarchical models)
* Milestone 3: Set up computational environment with required libraries (PyMC3, JAX)

## Implementation Phase
* Milestone 4: Implement the 'add-one-in' importance sampling algorithm
* Milestone 5: Construct the BCP repository with complete modules
* Milestone 6: Create diagnostic tools for analysing effective sample size and importance weight stability
* Milestone 7: Implement comparison methods (standard Bayesian intervals, split conformal, full conformal)
* Milestone 8: Validate implementation on simple test cases

## Sparse Regression Experiment
* Milestone 9: Prepare and validate the diabetes dataset
* Milestone 10: Reproduce the sparse regression experiment with well-specified prior (c=1)
* Milestone 11: Reproduce the experiment with misspecified prior (c=0.02)
* Milestone 12: Generate visualizations and analyze coverage rates and interval lengths

## Classification Experiment
* Milestone 13: Prepare the Wisconsin breast cancer dataset
* Milestone 14: Reproduce the classification experiment with appropriate metrics
* Milestone 15: Analyse empty prediction sets phenomenon mentioned in the paper

## Hierarchical Model Experiment
* Milestone 16: Generate simulated data for the hierarchical model experiments
* Milestone 17: Implement hierarchical Bayesian model with varying intercepts and slopes
* Milestone 18: Reproduce well-specified and misspecified hierarchical scenarios
* Milestone 19: Analyze group-wise coverage properties

## Extension Phase
* Milestone 20: Design one original extension (e.g., new model type, approximate posterior samples)
* Milestone 21: Implement and run experiments for the original extension
* Milestone 22: Analyze results and compare with the paper's approach

## Analysis and Reporting
* Milestone 23: Comprehensive analysis of all experimental results
* Milestone 24: Critical evaluation of method's strengths, limitations, and computational trade-offs
* Milestone 25: Complete first-year report with proper scientific structure
* Milestone 26: Prepare and deliver presentation for first-year review
* Milestone 27: Formulate potential research directions for the remainder of PhD

# Initial review of the paper
> This paper examines Bayesian Conformal Prediction (BCP), which integrates Bayesian posterior predictive with non-conformity score in conformal prediction frameworks.

> Conformal Prediction (CP) constructs prediction regions with guaranteed coverage properties without distributional assumptions. These regions contain the true outcome with a pre-specified probability (1-α) regardless of the data distribution—a crucial advantage for applications requiring reliable uncertainty quantification. Bayesian prediction provides well-calibrated uncertainty when the assumed model is correct but may exhibit poor coverage under model misspecification (M-open perspective). CP addresses this limitation by providing finite-sample frequentist guarantees without requiring model fidelity.

> By integrating these complementary approaches, BCP presents a promising synthesis. Building upon the paper’s methodology, I would like to do some extension research in BCP. Vovk et al. (2005, Theorem2.10) establishes that conformal predictors are at minimum equivalent to conservatively valid predictors. Building upon this property, we investigate how conformity measures derived from Bayesian posterior predictives preserve statistical guarantees while yielding more efficient inference. Caprio, Sale, and Hüllermeier (2023, Proposition 7) further establishes that any conformal prediction region can be refined to generate strictly smaller prediction sets while maintaining identical coverage properties. 

> These theoretical results suggest pathways for optimizing BCP through strategic prior specification and likelihood selection. Our research aims to develop enhanced methodologies that leverage both paradigms' strengths: incorporating structured prior information from Bayesian statistics while preserving the coverage guarantees of conformal prediction. This synthesis offers potential improvements over both standard Bayesian approaches and traditional conformal prediction methods.







