# Project 3: Active Learning for Learning-to-Defer

## Overview

Project 3 explores human-AI collaboration using **Learning-to-Defer (L2D)** and **Active Learning** on the AG News dataset.

The goal is to train an AI classifier that can either make a prediction itself or defer the decision to an expert when the expert is expected to perform better.

The project includes four main tasks:
1. Baseline classification
2. Simulated expert
3. Learning-to-Defer
4. Active Learning for expert competence discovery


## Dataset

The project uses the **AG News** dataset with four classes:

- World
- Sports
- Business
- Sci/Tech

The training set contains **120,000 samples** and the test set contains **7,600 samples**.

The test set is used only for final evaluation.


## Task 1: Baseline Classification

A text classifier is trained using:

- TF-IDF text representation
- Logistic Regression
- Unigram and bigram features

### Result

**Test Accuracy: 91.87%**

The model performs especially well on Sports, while most confusion occurs between Business and Sci/Tech.


## Task 2: Simulated Expert

A simulated **Business & Technology Specialist** is introduced.

The expert is intentionally imperfect and has different competence levels across classes:

| Class | Designed Accuracy |
|---|---:|
| World | 70% |
| Sports | 65% |
| Business | 97% |
| Sci/Tech | 96% |

### Result

**Expert Test Accuracy: 81.03%**

The expert is weaker than the AI overall but performs better on Business and Sci/Tech, creating complementary capabilities.


## Task 3: Learning-to-Defer

A competence model estimates:

`P(expert correct | x)`

The system compares this value with the AI confidence.

The prediction is deferred to the expert when the estimated expert competence is higher than the AI confidence.

### Results

| Metric | Result |
|---|---:|
| AI Accuracy | 91.87% |
| Expert Accuracy | 81.03% |
| Human-AI Team Accuracy | 95.09% |
| Coverage | 82.17% |
| Deferral Rate | 17.83% |
| Routing Accuracy | 84.58% |
| Oracle Accuracy | 98.95% |

The Learning-to-Defer system improves the AI baseline by **3.22 percentage points**.


## Task 4: Active Learning

In Task 4, expert predictions are initially unavailable.

The system actively chooses which samples should be sent to the expert in order to efficiently learn the expert's competence profile.

Three strategies are compared:

- Random Querying
- Competence Uncertainty Sampling
- Deferral-Aware Uncertainty with Diversity

The main strategy is **Competence Uncertainty Sampling**, which queries samples where the competence model is most uncertain.


## Key Active Learning Result

With only **1,000 expert queries**:

- Only **0.83%** of the 120,000 training samples are queried
- Human-AI Team Accuracy: **94.57%**
- Routing Accuracy: **82.47%**
- Recovery of full L2D improvement: **83.67%**

This is only **0.52 percentage points below** the full-information Learning-to-Defer system.

The experiments show that uncertainty-based Active Learning is particularly useful when the expert-query budget is limited.


## Project Interface

The Django interface displays results for all four tasks, including:

- Baseline classifier performance
- Simulated expert performance
- AI vs expert comparison
- Learning-to-Defer metrics
- Class-wise deferral behaviour
- Active Learning query-budget comparisons
- Performance plots and tables

The interface also provides:

**Run Full Analysis**

Reruns Tasks 1–4, updates all experiment results, and regenerates the PDF report.

**Download Project Report**

Downloads the latest generated PDF containing the experimental design, design choices, results, discussion, and conclusions.
