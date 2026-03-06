# Project Title
*Improving Low-Resource Sentence Embedding Learning via Augmentation-Based Consistency Regularization*

---

## 1. Motivation

Training sentence embedding models (such as SBERT) in **low-resource settings (50–100 samples)** is challenging because:

* Models overfit to surface forms
* Small semantic-preserving changes (paraphrases) can cause large embedding shifts
* Standard contrastive learning lacks robustness

A recent paper on **prompt tuning** shows that enforcing **consistency between original and augmented samples using L2 regularization**, especially with **worst-case augmentation selection**, significantly improves robustness in low-data regimes.

**Our goal** is to **reuse this core idea** in a **different task**:
**contrastive sentence embedding learning**, instead of prompt tuning.

---

## 2. Core Idea (High-level)

> If two sentences have the same meaning, their embeddings should be close — even under semantic-preserving augmentations.

We enforce this by:

* Generating augmented versions of each sentence
* Selecting the **hardest augmentation** (most different embedding)
* Explicitly constraining embeddings to remain close

This improves **robustness and performance** when training data is scarce.

---

## 3. Task and Model

### Task

* Sentence similarity / paraphrase learning
* Evaluated on STS-style benchmarks

### Model

* **Sentence-BERT (SBERT)** bi-encoder
* Base encoder: BERT / MiniLM / RoBERTa

---

## 4. Data Regime

We explicitly focus on **low-resource settings**:

* This is intentional and central to the research question

---

## 5. DataSet



## 6. Data Augmentation Strategy

For each original sentence ( x ):

### Augmentations (offline)

We generate **two semantic-preserving augmentations**:

1. **AEDA** (punctuation-based noise)
2. **Back Translation (BT)**

   * English → German → English
   * Using MarianMT (`Helsinki-NLP/opus-mt-en-de`, `opus-mt-de-en`)

So we have:

* Original: ( x )
* Augmentations: ( ~x_AEDA, ~x_BT )

---

## 7. Worst-Case Augmentation Selection (CWL)

Inspired by the base paper’s **Constraint-guided Worst-case Learning (CWL)**.

For each sentence:

1. Encode all versions:

   * h = f(x) 
   * h_A = f(~x_AEDA) 
   * h_B = f(~x_BT) 

2. Select the hardest augmentation (h*):
   
   * max (h-h_)^2 

**Only the hardest augmentation is used** in training.
The other augmentation is ignored for that step.

---

## 8. Training Objective

### 8.1 Mean Squared Loss (Main Task)

We apply MSE loss on:

* Cosine Similarity of two sentence (x1,x2) and the scaled similarity score.

---

### 8.2 Consistency Regularization (Robustness)

We enforce embedding consistency between original and hardest augmentation:

* L_{cons} = | f(x) - f(~x*) | ^ 2


This prevents unstable embedding drift.

---

### 8.3 Final Training Loss

* L = L_{CL} + lambda * L_{cons}


* lambda controls strength of consistency regularization
* Tuned empirically (e.g., 0.1 – 1.5)

---

## 9. Key Design Choices (Important Clarifications)

* Augmented sentences are **NOT treated as positive pairs**
* Consistency is enforced **via L2 regularization only**
* Augmentations are generated **offline**
* Only **one augmentation per sample** is used per step (CWL)

---

## 10. Baselines for Comparison

We compare against:

1. Standard SBERT (no augmentation)
2. SBERT + augmentation only

---

## 11. Evaluation

### Performance

* STS Spearman correlation

### Robustness

* Perturbed test data (e.g., **PWWS attacks**)
* Measure performance drop under semantic-preserving perturbations

---

## 12. Expected Outcomes (Hypothesis)

| Training Data Size(%) | Expected Best Method |
| ------------------    | -------------------- |
| 10% to 30%            | **Our method**       |
| 30% to 60%            | Comparable           |
| 60% to 100%           | Standard SBERT       |

This mirrors the behavior observed in the base paper.

---

## 13. Contribution Summary (Paper-ready)

* We adapt augmentation-based consistency regularization from prompt tuning to contrastive sentence embedding learning.
* We introduce worst-case augmentation selection in embedding space.
* We show significant gains in low-resource training scenarios.
* We demonstrate improved robustness to semantic perturbations.

## 14. Results (uptil now)

### Vanilla BERT (not finetuned) performance

> Spearman Correlation (Test DataSet): **0.4729**

### 14.1. Split: `train-10`

The split has 10% of training data (~550 samples)

> SBERT: **0.7441**
> Our Method (*lambda = 0.1*): **0.7733**


### 14.2. Split: `train-20`

The split has 20% of training data (~1100 samples)

> SBERT: **0.7788**
> Our Method (*lambda = 0.1*): **0.7964**


### 14.3. Split: `train-40`

The split has 40% of training data (~2300 samples)

> SBERT: **0.8192**
> Our Method (*lambda = 0.1*): **0.8320**


There is a steady reduction in delta (Our Method- Vanilla SBERT) when the dataset size increases as expected.