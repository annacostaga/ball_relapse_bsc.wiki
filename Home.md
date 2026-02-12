# Gene centric simulation framework

## Overview

This repository `src/gene_centric_simulations/` provides a minimal simulation framework for studying regression models under biologically structured effect patterns.

The framework enables controlled experiments involving:

* Positive and negative main effects
* Positive and negative interaction effects
* Sparse vs dense structures
* Variable sample sizes
* L1-regularized estimation via convex optimization

The repository contains only two files:
`main_simulations_constraints.R`
`functions_simulations_constraints.R`

All simulations are controlled via parameters defined at the top of `main_simulations_constraints.R`

## Getting started

1. Install dependencies
```{r }
install.packages(c("CVXR", "dplyr"))
```

1. Configure Simulation Parameters
Open `main.R`

2. Modify only the parameter block:

```{r }
n_samples_vec <- c(20, 50, 100)
n_reps <- 100

n_regions <- 20
n_pos_regions <- 5
n_neg_regions <- 5
n_pos_interactions <- 3
n_neg_interactions <- 3
```

3. Run

```{r }
source("main.R")
```


## Model Structure: Constrained regression model

The data-generating process follows:

$y = \beta_0 + X\beta + \sum_{i<j} \gamma_{ij} X_i X_j + \varepsilon$

Where:

* $X$ is Gaussian
* Main effects may be positive or negative
* Interactions occur between selected region pairs
* Noise is Gaussian

Estimation solves:

$\min_{\beta} \|X\beta - y\|^2 + \lambda \|\beta\|_1$

using `CVXR` R package.

## File Documentation

**main_simulations_constraints.R**

Responsible for:

* Parameter definition
* Coefficient generation
* Simulation loops
* Result export: simulation coefficients

Users only modify the parameter block.


***

**functions_simulations_constraints.R**

`simulate_coefficients()`

Generates structured main and interaction effects.

`generate_X()`

Creates synthetic datasets from the coefficient structure.

`evaluate_cvxr_constrain_regression()`

Fits L1-regularized regression using convex optimization.

`run_simulation_for_n()`

Repeats simulations for a fixed sample size.



