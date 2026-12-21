---
layout: page
title: Speech Intelligibility through Latent fMRI
description: Classifying audio intelligibility via a learned fMRI representation
importance: 3
category: neural decoding
---

**Academia Sinica, Taiwan · with Dr. Yu Tsao · 2026**

How does the brain's response relate to whether speech is intelligible? This project builds a pipeline that classifies
the **binary intelligibility** of an audio clip by passing it through a **latent fMRI** representation.

- **Three components, pretrained separately and then joined end to end:** an audio-to-fMRI CNN, a Perceiver-style
  cross-attention bridge over fMRI features, and an fMRI-to-intelligibility CNN.
- **Brain-region analysis.** Comparing classification accuracy across brain regions, the **right precentral gyrus**
  gives the best result, **80.5% accuracy**.
