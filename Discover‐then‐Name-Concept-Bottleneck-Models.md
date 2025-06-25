**Paper**: https://arxiv.org/pdf/2407.14499

**Code**: https://github.com/neuroexplicit-saar/Discover-then-Name

## Project Overview

I will reproduce the key experiments from "Discover-then-Name: Task-Agnostic Concept Bottlenecks via Automated Concept Discovery," a method that automatically discovers interpretable concepts using Sparse Autoencoders and assigns them human-readable names for improved neural network interpretability. This approach addresses a key limitation of traditional Concept Bottleneck Models by eliminating the need for expensive manual concept annotations while maintaining interpretability.

DN-CBMs work through three stages: (1) learning concepts via Sparse Autoencoders trained on CLIP embeddings with L1 sparsity penalties, (2) automatically naming concepts by matching them to a predefined vocabulary using vision-language models, and (3) classification using a linear layer trained on the discovered concept representations. The method shows promise for creating interpretable models without requiring domain expertise for concept annotation.

The authors have released their code on GitHub, which I will use to reproduce their experiments.

## Reproduction Scope

I will attempt to reproduce 5 experiments from the original work:

* **Task-Agnosticity and Accuracy of Concepts (Qualitative)**: Visualising top activating images for discovered concepts across datasets to assess semantic consistency
* **Clustering Concept Vectors**: Evaluating how well semantically related concepts cluster together in latent space
* **Classification Performance**: Measuring DN-CBM classification accuracy across multiple datasets
* **Local Explanations**: Generating concept-based explanations for individual predictions
* **Global Explanations**: Identifying concepts most important for each class overall

**Target Datasets**: ImageNet, Places365, CIFAR-10, CIFAR-100

**SAE Training Data**: Conceptual Captions 3M dataset

I will not reproduce the user study or concept intervention experiments due to time constraints and missing implementation scripts.

## Expected Methodology

### Stage 1: Concept Discovery
Train Sparse Autoencoders on CLIP ResNet-50 embeddings from Conceptual Captions 3M

### Stage 2: Concept Naming  
- Extract concept embeddings by applying SAE decoder to standard basis vectors
- Compute cosine similarity with CLIP embeddings of vocabulary terms
- Assign each concept the name of the most similar vocabulary term

### Stage 3: Classification
- Train linear classifiers on sparse concept representations
- Evaluate on ImageNet, Places365, CIFAR-10, and CIFAR-100

## Timeline

**Milestone 1 (by June 15th)**: Get the code running and complete reproduction of the basic experiments including concept discovery, naming, and classification performance evaluation across all target datasets.

**Milestone 2 (by June 25th)**: Finish writing the full reproducibility report.