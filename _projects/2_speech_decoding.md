---
layout: page
title: Speech Decoding from Intracortical Signals
description: Utah-array neural activity → Whisper decoder; 11.76% WER on a 125k-word vocabulary
importance: 2
category: neural decoding
---

**Purdue University · Makin Lab, with Prof. Joseph Makin · Aug 2025 – May 2026**

An end-to-end approach to decoding attempted speech from neural activity recorded with Utah arrays in a participant with ALS.

- **Architecture.** A CNN-based feature extractor captures local temporal structure in the neural signals, and a transformer
  models global features across time. Together they map neural activity into **Whisper-compatible spectrogram embeddings**.
- **Direct word prediction.** The transformer's embeddings are connected directly to **Whisper's decoder**, so the model
  predicts words without an intermediate phoneme stage.
- **Result.** **11.76% word error rate** on 1,450 test sentences with a **125,000-word vocabulary**.
