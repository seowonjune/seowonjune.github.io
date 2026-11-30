
---
title: "MIG-COW: Transferable Adversarial Attacks on Deepfake Detectors via Gradient Decomposition"
author: "Wonjune Seo*, Joonhyuk Baek*, Yeseong Jung*, Saerom Park†"
date: "2025-10-27"
journal: "ACM Multimedia 2025"
external_url: "https://dl.acm.org/doi/10.1145/3746027.3761986"
arxiv_url: "https://arxiv.org/abs/2610.30914"
image: "/images/migcow-overview.png"
description: "Exploring shared and model-specific vulnerabilities across CNN and ViT deepfake detectors through gradient decomposition."
tags:
  - "Adversarial Attack"
  - "Deepfake"
---

*Equal contribution.

[Paper](https://dl.acm.org/doi/10.1145/3746027.3761986) · [arXiv](https://arxiv.org/abs/2610.30914)

## TL;DR

Adversarial examples often fail to transfer across deepfake detectors with different architectures, particularly CNNs and Vision Transformers. We propose **MIG-COW**, an ensemble attack framework that combines momentum-integrated gradients with consensus-orthogonal decomposition to capture both shared and model-specific vulnerabilities. Our experiments demonstrate strong white-box attack performance and highlight the importance of surrogate model selection for adversarial transferability.

## Overview

![MIG-COW Overview](/images/migcow-overview.png)
