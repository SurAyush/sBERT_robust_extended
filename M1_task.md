# 📘 M1 TEMPLATE (FOR WORD DOCUMENT)

---

## 1. Background

Recent advances in deep learning have led to the development of powerful pre-trained language models that learn general-purpose text representations. Among them, sentence embedding models such as Sentence-BERT (SBERT) are widely used for downstream tasks including semantic textual similarity, information retrieval, document clustering, and scientific text analysis. These models are typically trained using contrastive learning objectives that encourage semantically similar sentences to have closer representations in the embedding space.

Despite their effectiveness, training sentence embedding models remains challenging in low-resource settings, where only a limited number of labeled training instances are available. In such scenarios, models often suffer from poor generalization and lack robustness to minor linguistic variations, such as paraphrasing or synonym substitution. This issue is particularly prominent in scientific text mining, where terminology is precise and annotated data is costly to obtain.

Recent research in prompt tuning for text classification has shown that robustness can be improved by combining data augmentation with consistency regularization, specifically by constraining the distance between model outputs for original and augmented samples using an ℓ2 norm. However, these approaches primarily operate at the prediction (logit) level and are designed for masked language modeling frameworks. Whether similar robustness principles can be effectively applied to representation learning for sentence embeddings remains underexplored.

---

## 2. Objective

The objective of this project is to investigate the effectiveness of augmentation-based consistency regularization for improving sentence embedding learning under low-resource settings. Inspired by recent robustness-enhancing methods in prompt tuning, we aim to analyze whether enforcing consistency between embeddings of original and augmented text samples can improve performance and robustness in contrastive learning frameworks such as SBERT.

Specifically, this project seeks to evaluate the impact of combining data augmentation techniques with embedding-level regularization on both general-purpose and scientific text datasets when training data is limited.

---

## 3. Problem Statement

Although contrastive learning methods such as SBERT and SimCSE have demonstrated strong performance in sentence representation learning, their robustness under limited training data remains a concern. In low-resource settings, small perturbations in input text—such as synonym substitution or paraphrasing—can lead to significant changes in learned representations, negatively affecting downstream performance.

Prior work on robust scientific text classification has shown that consistency regularization between original and augmented inputs can improve robustness when applied at the output level. However, it is unclear whether similar techniques can be effectively extended to sentence embedding models that rely on representation-level similarity rather than classification logits.

Therefore, the core problem addressed in this project is:
**Can augmentation-based consistency regularization improve the robustness and performance of sentence embedding models trained with contrastive learning, particularly in low-resource settings and across both general-purpose and scientific text domains?**

---

## 4. Dataset Description

This study uses two benchmark datasets to evaluate both general-purpose and scientific-domain sentence representations.

### 4.1 STS-B (Semantic Textual Similarity Benchmark)

The STS-B dataset consists of sentence pairs annotated with similarity scores ranging from 0 to 5, indicating the degree of semantic similarity between the two sentences. It is a widely used benchmark for evaluating sentence embedding models.

* Task: Regression (semantic similarity)
* Domain: General-purpose text
* Number of samples: ~8,600 sentence pairs
* Evaluation metric: Pearson/Spearman correlation

---

### 4.2 SciCite Dataset

SciCite is a scientific citation intent classification dataset, where each citation sentence is labeled according to its rhetorical role, such as background, method, or result.

* Task: Multi-class classification
* Domain: Scientific text
* Labels: Background, Method, Result
* Number of samples: ~11,000 citation sentences
* Evaluation metric: Macro F1-score

---

## 5. Related Work

### 5.1 Robust Scientific Text Classification Using Prompt Tuning

Recent work on robust scientific text classification introduces a prompt tuning framework combined with data augmentation and ℓ2 regularization to improve robustness under limited labeled data. By enforcing consistency between predictions of original and augmented samples, the approach demonstrates significant gains in low-resource scenarios.

### 5.2 Sentence-BERT (SBERT)

Sentence-BERT extends BERT using a siamese network structure and contrastive learning objectives to produce semantically meaningful sentence embeddings. SBERT significantly improves efficiency and performance for similarity-based tasks but may suffer from reduced robustness in low-resource settings.

### 5.3 SimCSE

SimCSE proposes a simple contrastive learning framework for sentence embeddings by using dropout-based noise as data augmentation. While effective, SimCSE primarily relies on implicit regularization and does not explicitly enforce consistency between augmented representations.

---

## 6. Data Cleaning (To Be Performed)

For both datasets, the following preprocessing steps will be applied:

* Removal of empty or null sentences
* Normalization of whitespace and punctuation
* Lowercasing text (if applicable)
* Removal of duplicate sentence pairs (STS-B)
* Verification of label consistency (SciCite)

All preprocessing steps will be applied uniformly across training, validation, and test splits.

---

## 7. Exploratory Data Analysis (EDA)

The following analyses and visualizations will be performed to understand dataset characteristics:

### 7.1 Statistical Analysis

* Distribution of sentence lengths (mean, median, maximum)
* Vocabulary size estimation
* Label distribution (for SciCite)
* Similarity score distribution (for STS-B)

### 7.2 Visualizations

* Histogram of sentence lengths
* Bar chart of class distribution (SciCite)
* Histogram of similarity scores (STS-B)
* Word frequency plot (top 20 tokens)

These analyses will help identify data imbalance, noise, and potential challenges prior to model training.

---

## 8. Milestone M1 Outcome

By the end of M1, we will have:

* Identified the research gap and objective
* Downloaded and cleaned the datasets
* Conducted exploratory data analysis
* Reviewed relevant literature
* Established a clear experimental direction for subsequent milestones
