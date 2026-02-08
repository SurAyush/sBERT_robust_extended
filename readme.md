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
* Training via **contrastive (InfoNCE) loss**

---

## 4. Data Regime

We explicitly focus on **low-resource settings**:

* Training subsets of **50, 100, 200 samples**
* This is intentional and central to the research question

---

## 5. Data Augmentation Strategy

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

## 6. Worst-Case Augmentation Selection (CWL)

Inspired by the base paper’s **Constraint-guided Worst-case Learning (CWL)**.

For each sentence:

1. Encode all versions:

   * h = f(x) 
   * h_A = f(~x_AEDA) 
   * h_B = f(~x_BT) 

2. Select the hardest augmentation (h*):
   
   * max (h-h_)^2 

➡️ **Only the hardest augmentation is used** in training.
The other augmentation is ignored for that step.

---

## 7. Training Objective

### 7.1 Contrastive Loss (Main Task)

We apply InfoNCE loss on:

* Original sentence and its true positive: ( (x, x^+) )
* Hardest augmentation and the same positive: ( ~x*, x^+) )

* L_{CL} = L_{InfoNCE}(x, x^+) + L_{InfoNCE}(x*, x^+)


---

### 7.2 Consistency Regularization (Robustness)

We enforce embedding consistency between original and hardest augmentation:

* L_{cons} = | f(x) - f(~x*) | ^ 2


This prevents unstable embedding drift.

---

### 7.3 Final Training Loss

* L = L_{CL} + lambda * L_{cons}


* lambda controls strength of consistency regularization
* Tuned empirically (e.g., 0.5 – 1.5)

---

## 8. Key Design Choices (Important Clarifications)

* Augmented sentences are **NOT treated as positive pairs**
* We **do not** apply contrastive loss directly between ( x ) and ( ~x )
* Consistency is enforced **via L2 regularization only**
* Augmentations are generated **offline**
* Only **one augmentation per sample** is used per step (CWL)

---

## 9. Baselines for Comparison

We compare against:

1. Standard SBERT (no augmentation)
2. SBERT + augmentation only
3. (Optional) SimCSE

---

## 10. Evaluation

### Performance

* STS Spearman correlation
* Paraphrase classification accuracy / F1

### Robustness

* Perturbed test data (e.g., **PWWS attacks**)
* Measure performance drop under semantic-preserving perturbations

---

## 11. Expected Outcomes (Hypothesis)

| Training Data Size | Expected Best Method |
| ------------------ | -------------------- |
| 50–100 samples     | **Our method**       |
| 200–500 samples    | Comparable           |
| Large datasets     | Standard SBERT       |

This mirrors the behavior observed in the base paper.

---

## 12. Contribution Summary (Paper-ready)

* We adapt augmentation-based consistency regularization from prompt tuning to contrastive sentence embedding learning.
* We introduce worst-case augmentation selection in embedding space.
* We show significant gains in low-resource training scenarios.
* We demonstrate improved robustness to semantic perturbations.