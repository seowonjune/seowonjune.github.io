
---
title: "ReQOR: Operator-Discrepancy Subspace Repair for Quantization-Conditioned Backdoors in Large Language Models"
author: "Wonjune Seo, Minkyung Park, Saerom Park†"
date: "2026-11-24"
journal: "ICLR 2027"
arxiv_url: "https://arxiv.org/abs/2611.32755"
image: "/images/reqor-overview.png"
description: "Training-free repair of quantization-conditioned backdoors in LLMs using only benign calibration data."
tags:
  - "LLM Security"
  - "Quantization"
  - "Backdoor"
---

[Paper](https://arxiv.org/pdf/2611.32755) · [arXiv](https://arxiv.org/abs/2611.32755) · [Code](https://github.com/seowonjune/ReQOR)

## TL;DR

Quantization can activate hidden backdoors in large language models that behave normally at full precision, creating a security gap between model validation and deployment. We propose **ReQOR**, a training-free defense that identifies and repairs quantization-induced operator discrepancies using only benign calibration data. By restoring full-precision computation along dominant discrepancy directions, ReQOR effectively suppresses malicious behaviors while largely preserving benign utility, without requiring attack information or gradient-based optimization.

## Overview

![ReQOR Overview](/images/reqor-overview.png)
