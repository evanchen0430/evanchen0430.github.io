---
layout: page
title: EEG Stress Detection & EMG Gesture Decoding
description: Real-time BCI models for stress (97.92%) and body movements (94.01%)
importance: 4
category: neural decoding
github: https://github.com/evanchen0430/stress_detection
---

**Academia Sinica, Taiwan · Brain–Computer Interface Intern with Dr. Yu-Te Wang · Jun – Dec 2024**

- **Stress detection.** A CNN optimized for **real-time** stress detection from **20-channel EEG**. It extracts three
  levels of features for robustness and reaches **97.92% accuracy**.
  The EEG data come from an arithmetic task under time pressure.
- **Gesture decoding.** Classification of **8 body movements** from **3-channel EMG** (shoulder, bicep, forearm) with a CNN,
  reaching **94.01% accuracy**.
- **EMG to music.** An automatic Python pipeline that takes a user's EMG signal, predicts the gesture and generates
  motion-specific music with a melody-generation LLM.
- **Data collection.** EEG recordings for stress detection and for imagery visual evoked potentials (VEP).

Code: [evanchen0430/stress_detection](https://github.com/evanchen0430/stress_detection)
