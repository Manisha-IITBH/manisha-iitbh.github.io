---
title: "Psychometric Compression of Structured Benchmarks: Multidimensional IRT and Stratum-Constrained Subset Selection for Multi-Field VLM Evaluation"
collection: publications
category: conferences
permalink: /publication/psychometric-compression-of-structured-benchmarks
excerpt: "A 200-clip subset (15%) of the SteelBench video benchmark, chosen with a 3-D graded IRT model and per-stratum floors, predicts held-out model scores with 1.21 pp mean error, keeps capability rankings at τ ≥ 0.94, and covers all 31 deployment conditions."
date: 2026-12-01
venue: "ACM CODS 2026, India"
pdfurl: "/files/cods26_compression.pdf"
slidesurl: "/files/cods26_PsychometricCompression.pdf"
posterurl: "/files/cods26_psychometriccompression_A0.pdf"
citation: >-
  Suryanarayana R Yarrabothula*, Manisha Chawla*, Sandeep Vadlamudi, Tokachichu Kedarnath,
  Gajendra Kumar Agrawal, Gagan Raj Gupta, and Antariksh Gupta,
  "Psychometric Compression of Structured Benchmarks: Multidimensional IRT and Stratum-Constrained Subset Selection for Multi-Field VLM Evaluation,"
  <i>ACM CODS 2026</i>, India, 2026. (*Equal contribution)
---

## Overview

This work studies how to **compress a structured benchmark**, replacing a large test set with a small subset that still ranks models correctly, when each example yields many graded responses and only a few models have been evaluated.

Using **SteelBench**, an industrial safety video benchmark, the work fits a hierarchical polytomous Item Response Theory (IRT) model with a three-dimensional ability structure, and selects a 200-clip subset using Fisher information with per-stratum coverage constraints. The resulting **SteelBench-mini** is released with a validity statement and a benchmark-agnostic implementation.

This is joint work between IIT Bhilai, Steel Authority of India Ltd. and Chhattisgarh Institute of Technology.

## Resources

- **PDF:** [Download Paper](/files/cods26_compression.pdf)
- **Slides:** [View Presentation](/files/cods26_PsychometricCompression.pdf)
- **Poster:** [View Poster](/files/cods26_psychometriccompression_A0.pdf)

## Abstract

Item response theory offers a principled approach to benchmark compression, but existing methods for LLM leaderboards typically assume dichotomous items and a large pool of evaluated models. Structured benchmarks challenge both assumptions, as a single video clip can produce multiple graded responses spanning distinct capabilities, while newly released benchmarks may include only a small number of black box models. We present a case study of whether this richer response structure supports reliable benchmark compression with a limited model pool.

Using SteelBench, an industrial safety benchmark with 9 models, 1,345 video clips, and 13,364 field items, we fit a hierarchical polytomous IRT model with a confirmatory three dimensional ability structure using only black box outputs. Model rankings differ substantially across capabilities, with 56 of 108 cross dimension model pair orderings reversing in the raw sub-scores. This holds for every grouping of the field families into dimensions and is not produced by random groupings. A unidimensional ability estimate is negatively rank correlated with two of the three capability scores, whereas dimension specific abilities closely track their corresponding scores, reaching Kendall's τ of 0.97.

We then construct a 200 clip compressed benchmark using Fisher information with per stratum coverage constraints. The selected subset covers all 31 deployment strata, while unconstrained information maximization leaves 17 strata unrepresented. Leave one model out validation refits the same multidimensional model without the held out model. In it, the compressed benchmark reconstructs held out aggregate scores with a mean absolute error of 1.21 percentage points (95% CI [0.8, 1.7]). It preserves capability rankings at τ ≥ 0.94.

We further identify limits of compression. Random sampling estimates aggregate score levels at least as accurately, aggregate rankings are hard to preserve because the nine models span only 0.10 in score, and errors grow outside the calibrated ability range. We release SteelBench-mini with a validity statement, a disjoint development subset, and a benchmark agnostic implementation for reproducible benchmark compression.

## Key Results

- A **200-clip subset (15%)** of SteelBench covers all **31 deployment strata**; unconstrained selection leaves 17 unrepresented.
- Reconstructs held-out aggregate scores with **1.21 pp** mean absolute error.
- Preserves capability rankings at **Kendall's τ ≥ 0.94**.

## Keywords

Benchmark compression, item response theory, vision-language models, efficient evaluation, multidimensional IRT.
