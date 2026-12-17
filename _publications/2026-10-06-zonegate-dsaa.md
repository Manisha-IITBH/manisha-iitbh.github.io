---
title: "ZoneGate: Deployment-Readiness Audit of Vision-Language Models for Industrial Safety Monitoring"
collection: publications
category: conferences
permalink: /publication/zonegate-dsaa
excerpt: "ZoneGate: an auditable per-zone gate that decides where vision-language models can assist CCTV safety review in an operating steel plant, and where a human safety officer must take over."
date: 2026-10-06
venue: "13th IEEE International Conference on Data Science and Advanced Analytics (DSAA 2026), New Delhi, India"
pdfurl: "/files/DSAA26_ppr.pdf"
slidesurl: "/files/ZoneGate_DSAA.pdf"
certificateurl: "/files/ZoneGate_DSAA2026_Presentation_Certificate.pdf"
citation: >-
  SN Reddy Yarrabothula, Manisha Chawla, and Gagan Raj Gupta,
  "ZoneGate: Deployment-Readiness Audit of Vision-Language Models for Industrial Safety Monitoring,"
  <i>13th IEEE International Conference on Data Science and Advanced Analytics (DSAA 2026)</i>, New Delhi, India, October 6–9, 2026.
---

## Overview

This work presents **ZoneGate**, an auditable framework that decides, zone by zone, whether a vision-language model (VLM) can be trusted to assist CCTV safety review in an operating integrated steel plant, or whether review must stay with a human safety officer.

Through a live pilot at the plant, nine VLMs were audited across 1,345 CCTV clips from 14 production zones. ZoneGate routes a zone to model-assisted review only when a calibrated, label-free feasibility check is met, and abstains otherwise, keeping the final safety decision with the officer.

## Resources

- **PDF:** [Download Paper](/files/DSAA26_ppr.pdf)
- **Slides:** [View Presentation](/files/ZoneGate_DSAA.pdf)
- **Certificate:** [Presentation Certificate](/files/ZoneGate_DSAA2026_Presentation_Certificate.pdf)

## Abstract

Operating steel plants are watched by dense CCTV networks that produce far more video than safety teams can review with consistent care. Vision-language models could help triage this footage; however, deployment requires first establishing where the model can be trusted and where human oversight remains indispensable. At one operating integrated steel plant we ran a live pilot and audited nine vision-language models for per-zone deployment readiness across 1,345 clips and 14 production zones. We present ZoneGate, an auditable gate that routes a zone to model-assisted review or delegates to a human safety officer. Under a safe risk tolerance, no zone clears the thresholds across all nine models and after per-zone calibration. The decision is then whether to route a zone, not which model to route, to a VLM or to human review. Given that the limit is the model's over-cautious safety reasoning under partial visibility, deployability follows the price a plant places on a false alarm. The model can still be deployed as a review assistant in a Human-in-Loop safety system, reducing the officer's median review time from 9.2 to 3.2 minutes while the safety call remains with the officer.

## Key Contributions

- Proposed **ZoneGate**, an auditable per-zone gate that routes a production zone to model-assisted review or abstains, based on a calibrated, label-free feasibility check.
- Ran a live deployment pilot of model-assisted safety review at an operating steel plant, auditing 9 VLMs from both closed- and open-weight families.
- Showed that VLM assistance reduces a safety officer's median review time from **9.2 to 3.2 minutes**, while the safety decision remains with the officer.

## Index Terms

Vision-language models, industrial safety review, human-in-loop systems, VLM deployment audit, selective classification.
