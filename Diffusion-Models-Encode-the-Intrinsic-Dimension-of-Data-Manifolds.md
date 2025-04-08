## **General**

* [Link to Paper](https://arxiv.org/abs/2212.12611)
* [Link to Code](https://github.com/GBATZOLIS/ID-diff?tab=readme-ov-file)

## **Reproducibility Plan**

#### **1. Download GitHub repo and evaluate run-ability.**
* Identify key barriers to direct reproducibility (14th April).
* Identify critical components for reproducibility objective (25th April).
* Recreate ran environment (30th April).

#### **2. Validate synthetic image data result** 
* Reproducing trained diffusion model.
* Run intrinsic dimension algorithm (21st May).

#### **3. Validate MNIST result** 
* Reproducing trained diffusion model.
* Run intrinsic dimension algorithm (4th June).

#### **4. Write Report**
* Send to supervisor (21st June).
* Submit (30th June).


## **Initial Critiques of Paper/Code**

#### **Paper:**

* Hyperparameters like the number of score vectors or the sampling time are not properly researched. The paper mentions that these parameters are important for the results found, but no results are given as to how sensitive the algorithm is to them.
* At first glance, we are only given the hyperparameters for the auto-encoder used in the MNIST and synthetic image data, but not for the diffusion models used in the other given results.
* The underlying algorithms and theory are very well explained and easy to understand.
* The method introduced in the paper is evaluated on many datasets, with comparisons to other common methods that measure intrinsic dimensionality.

#### **Code:**

* GitHub page has too many files, it is initially hard to tell what sections are necessary to recreate paper. 
* No Python version is given in the GitHub or in the paper, which makes it less reproducible.
* The req.txt file is also similarly bloated, a separate branch with only the files and requirements necessary to recreate paper results would make it easier.
* The ReadMe is easy to understand, and in a more slim version of the code would make reproducibility very easy. 