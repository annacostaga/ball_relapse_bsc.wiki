# Gene centric simulation framework

## Overview

This repository `src/simulation_framework/` provides a simulation framework for studying regression models under biologically structured effect patterns.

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

This function builds the ground-truth coefficient structure.

You specify:

* Total regions
* How many activators
* How many repressors
* How many positive interactions
* How many negative interactions

**Step 1) Create main effects** by randomly choosing the n_pos_regions, n_neg_regions, and others = 0.
The effect sizes come from:

```{r }
rexp(n, rate = 1)
```

So they are **positive and right-skewed**, which is realistic biologically.

**Step 2) Generate all possible interactions**: All pairwise combinations, then classify interactions (pos-pos: eligible for positive interaction, neg-neg: eligible for negative interaction, mixed: 0)

**Step 3) Assign interaction coefficients**: Randomly select: `n_pos_interactions`, `n_neg_interactions` and assign positive or negative effects.

**Step 4: Enforce hierarchy constraint**: 

```{r }
main beta = 0 if region is in an interaction
```

So if a region participates in an interaction: Its main effect is set to 0

This simulates pure interaction effects.


***

`generate_stateful_bimodal_data()`

It simulates Chicago-score like signals.

**Core idea**

Each region:
* Has a state (activation, repression, neutral)
* Generates bimodal signals
* Uses a sigmoid transformation

**Step 1: Create latent signal**

```{r }
latent_signal ~ N(0, 2)
```

This drives correlations across regions.

**Step 2: State-dependent mixture**

Each region is bimodal:
* Low mode: mean = -2
* High mode: mean = 2

Probability of being in high mode depends on state:

* Activator: High latent signal → higher probability of high mode
* Repressor: High latent signal → higher probability of LOW mode
* Neutral: Probability independent of latent signal

Generate the mixture indicator based on the state-dependent probability.

Generate the raw scores from the two modes and combine them.



**Step 3: Sigmoid transformation**


***

`generate_X()`

Creates synthetic datasets from the coefficient structure.


1. Reads true betas
2. Infers region states
3. Generates X: using the `generate_stateful_bimodal_data()` function
4. Generates y: Start with noise and then add main and interaction effects
5. Create pos_summ, neg_summ: Binary vectors encoding prior knowledge. These guide constraints later. (pos_summ = 1 if beta > 0; neg_summ = 1 if beta < 0)


***

`get_interactions()`: build full design matrix

**Step 1: Assign region states**

Using pos_summ / neg_summ:

* activation
* repression
* bivalent
* neutral

**Step 2: Filter allowed interactions**:

Only keep biologically coherent pairs:

Allowed if:

* activation + activation
* repression + repression
* neutral combinations

anything involving bivalent

This reduces interaction explosion.


**Step 3: Create interaction matrix for each allowed pair**


***


`evaluate_cvxr_constrain_regression()`: Fits L1-regularized regression using convex optimization.


***

`run_simulation_for_n()`: Repeats simulations for a fixed sample size.

For each sample size:

1. Repeat simulation n_reps times
2. Generate X and y
3. Build interaction matrix
4. Fit constrained model
5. Store estimated betas

Output: dataframe of beta estimates

