# Project Plan

## Project Aim

The aim of this project is to reproduce and analyse the main findings of the original paper *Transformers Can Do Bayesian Inference*. The project focuses on whether Transformer-based Prior-Data Fitted Networks (PFNs) can learn to approximate the posterior predictive distribution from synthetic datasets sampled from a prior distribution.

The study mainly investigates:

* Approximating Gaussian processes with fixed hyperparameters
* Approximating Gaussian processes with hyperpriors
* Extension: Quantum-information datasets

## Timeline

### 20 April – 30 April: Literature Review

The main focus of this stage was to understand the original paper and identify the key claims to reproduce. This included reviewing the theoretical background, the estimation of the posterior predictive distribution, the loss function, and the architecture of PFNs.

### 1 May – 15 May: Approximating Gaussian Processes with Fixed Hyperparameters

This stage focused on generating synthetic datasets from Gaussian processes with fixed hyperparameters and finding suitable configurations for the PFN architecture. The goal was to reproduce the findings of the first experiment.

Main tasks:

* Generate synthetic datasets from Gaussian processes
* Study PFN architectures
* Analyse the results
* Test the first claim of the original paper

### 16 May – 31 May: Approximating Gaussian Processes with Hyperpriors

This stage focused on building a PFN for approximating Gaussian processes with hyperpriors. Since the posterior predictive distribution is not available in closed form in this setting, we also approximated the posterior predictive distribution using MCMC methods as a reference.

Main tasks:

* Generate synthetic datasets from Gaussian processes with hyperpriors
* Study MCMC methods
* Analyse the results
* Test the second claim of the original paper

### 1 June – 15 June: Extension to Quantum-Information Datasets

This stage focused on exploring sampling methods for generating synthetic datasets of quantum systems coupled to their environment.

Main tasks:

* Investigate how to generate synthetic quantum-information datasets
* Study PFN architectures for the extension task
* Use PFN-guided Bayesian optimisation to optimise a control channel
* Test the generality of the PFN framework

### 16 June – 26 June: Final Report

This stage focused on finishing the project report and organising the repository.

Main tasks:

* Summarise the findings
* Document the report
* Organise the code repository