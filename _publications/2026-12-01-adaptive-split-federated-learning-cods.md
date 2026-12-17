---
title: "Adaptive Split Federated Learning for Efficient Training and OOD-Robust Test-Time Inference"
collection: publications
category: conferences
permalink: /publication/adaptive-split-federated-learning
excerpt: "ASFL: split federated learning with activation caching and a gradient-norm router that picks the global or personalized model at test time, giving 96× less client compute, 4.5× less communication, and robust accuracy under OOD shift."
date: 2026-12-01
venue: "ACM CODS 2026, India"
pdfurl: "/files/Cods26_Adaptive_FL.pdf"
posterurl: "/files/cods26_ASFL_poster_A0.pdf"
codeurl: "https://github.com/Manisha-IITBH/ASFL"
citation: >-
  Anumula Chaitanya Sai*, Moyank Giri*, Manisha Chawla, and Gagan Raj Gupta,
  "Adaptive Split Federated Learning for Efficient Training and OOD-Robust Test-Time Inference,"
  <i>ACM CODS 2026</i>, India, 2026. (*Equal contribution)
---

## Overview

This work presents **Adaptive Split Federated Learning (ASFL)**, an efficient distributed training framework for resource-constrained edge devices that balances global generalization with local personalization.

ASFL uses a split architecture for efficient on-device computation and activation caching to lower communication overhead. At test time, a gradient-norm–based router decides whether each batch is served by the global model (ASFL-G) or the client's personalized model (ASFL-P), making inference robust to out-of-distribution (OOD) shifts.

## Resources

- **PDF:** [Download Paper](/files/Cods26_Adaptive_FL.pdf)
- **Poster:** [View Poster](/files/cods26_ASFL_poster_A0.pdf)
- **Code:** [GitHub Repository](https://github.com/Manisha-IITBH/ASFL)

## Abstract

Collaborative distributed training methods, including Federated Learning (FL) and Split Learning (SL), face considerable communication and computation costs and exhibit limited robustness to test-time distribution shifts, creating major barriers to their deployment on resource-constrained edge devices in real-world environments. Personalized models adapted using client-specific data frequently generalize poorly to out-of-distribution (OOD) test samples, whereas global models generally perform worse than personalized models on in-distribution (ID) data. These trade-offs motivate a balanced combination of global and personalized models at inference.

To address these issues, this study presents an efficient adaptive split federated learning framework that applies gradient-norm–based evaluation during inference to balance global generalization and local personalization effectively. The framework also combines Supervised Contrastive and Cross-Entropy loss functions to strengthen feature representations and thereby improve robustness to test-time distribution shifts. Overall, this work presents a novel approach that integrates lightweight, well-established techniques with distributed training frameworks to markedly enhance computational and communication efficiency while preserving predictive accuracy and improving it under distribution shift. The split architecture supports efficient on-device computation, whereas activation caching substantially lowers communication overhead.

Extensive evaluations on real-world medical imaging data, ISIC2019, and heterogeneously sampled benchmarks, including CIFAR10, FMNIST, VLCS, PACS, and OfficeHome, show that the approach delivers a 96× reduction in client-side computation cost and an average 4.5× reduction in communication overhead across baselines. Against the top-performing baseline, ASFL's global model improves average accuracy by 5.1–7.9 percentage points across all test settings, and under complete OOD shift the adaptive inference strategy exceeds it by 1.8 points.

## Key Results

- **96×** reduction in client-side computation cost.
- **4.5×** average reduction in communication overhead across baselines.
- **5.1–7.9 percentage points** higher average accuracy for the global model than the top-performing baseline.
- **+1.8 points** under complete OOD shift with adaptive inference.

## Keywords

Federated Learning, Split Learning, Personalisation, OOD detection.
