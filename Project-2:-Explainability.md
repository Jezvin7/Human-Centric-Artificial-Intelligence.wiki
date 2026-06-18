# Project 2: Explainability

## Overview

Project 2 focuses on model interpretability and model complexity using the Palmer Penguins dataset. The goal is to classify penguin species while allowing the user to observe the trade-off between predictive performance and model simplicity.

The target variable is `species`, which contains three classes:

* Adelie
* Gentoo
* Chinstrap

The implemented interface currently covers the first part of the project: decision tree interpretability, λ-based regularization selection, and logistic regression comparison.

---

## Dataset

The project uses the Palmer Penguins dataset, loaded through the `palmerpenguins` Python package.

The dataset contains the following features:

* species
* island
* sex
* year
* bill_length_mm
* bill_depth_mm
* flipper_length_mm
* body_mass_g

The target feature is:

```text
species
```

Rows with missing values are removed before training.

---

## Implemented Tasks

## Task 1: Decision Tree

A `DecisionTreeClassifier` is trained on the Palmer Penguins dataset.

The interface displays:

* the selected decision tree plot
* test accuracy
* number of leaves

The number of leaves is used as the interpretability-related complexity value for the decision tree.

```text
Ω(f) = number of leaves
```

---

## Task 2: λ-Based Regularization Selection

Several decision tree models are trained with different values of `max_leaf_nodes`.

Example candidate values:

```text
2, 3, 4, 5, 6, 8, 10, 15, 20, No limit
```

The λ slider does not directly control `max_leaf_nodes`. Instead, the system first trains multiple candidate models and then selects the model that maximizes:

```text
test accuracy − λΩ(f)
```

For decision trees:

```text
Ω(f) = number of leaves
```

This allows the user to control the trade-off between accuracy and interpretability.

A lower λ favours more accurate models, while a higher λ favours simpler models.

---

## Task 3: Logistic Regression

The same λ-based selection idea is also implemented for logistic regression.

Several logistic regression models are trained using different regularization strengths through the parameter `C`.

For logistic regression, the selected complexity measure is:

```text
Ω(f) = number of non-zero coefficients
```

This is suitable because L1-regularized logistic regression can shrink some coefficients exactly to zero, making the model simpler and easier to interpret.

The interface displays:

* selected logistic regression accuracy
* model complexity
* selected `C` value
* selection score
* coefficient table

---

## User Interface

The Project 2 interface includes:

* model type selection
* λ regularization slider
* selected model summary
* decision tree visualization
* logistic regression coefficient display
* trained model selection score table

The trained model table is used to make the λ-based selection transparent. It shows the accuracy, complexity, and selection score for each trained candidate model.

---
