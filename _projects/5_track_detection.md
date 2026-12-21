---
layout: page
title: Track Detection for Autonomous Racing
description: WeBACNN, 3,846 FPS track detection (46× faster than YOLOv8), and RaceGAN
importance: 1
category: earlier work
related_publications: true
---

**Autonomous Motorsports Purdue · Machine Learning Team Lead · Aug 2022 – Dec 2024**

Race cars move fast enough that camera frames blur, colors shift and lane markings disappear. Standard lane detectors are
too slow and too fragile for these conditions, so our team designed lightweight models specifically for racing.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/wba_flowchart.jpg" title="WeBACNN architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Weighted Branch Aggregation (WeBACNN). A global branch (large kernels and strides) and a local branch (small kernels and strides)
    are combined with region-dependent weights for the top, middle and bottom of the image.
</div>

- **WeBACNN.** Combines feature maps from different network depths with weights that vary by image region, balancing
  prediction speed and accuracy. It runs at **3,846 FPS** on a GPU (**128× faster** than real-time video and **46× faster than YOLOv8**)
  with **93% accuracy**.
- **RaceGAN.** A GAN with a feature-extractor block that guesses an initial lane probability, plus a WeBACNN backbone that reduces
  noise. It improves accuracy to **95.8%** on our racetrack data.
- **On the car.** WeBACNN steered a self-driving race-car prototype around a racetrack without manual control.

<div class="row justify-content-sm-center">
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/wba_result1.jpg" title="Prediction with WBA" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/wba_result2.jpg" title="Prediction with WBA" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/wba_result3.jpg" title="Prediction with WBA" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Track masks predicted with Weighted Branch Aggregation.
</div>

Before WeBACNN, I built a first lane-detection model on an **Inception V3** backbone and compared it with classical edge detection.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/inception_out.png" title="Inception V3 lane detection output" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Output of the early Inception V3–based model on road data.
</div>

Code: [WeBACNN](https://github.com/evanchen0430/ML-Lane-Weighted-Branch-Aggregation) ·
[lane-GAN](https://github.com/evanchen0430/lane-GAN) ·
[RaceGAN](https://github.com/ghosh64/RaceGAN).

This work led to two papers {% cite ghosh2024weighted ghosh2025racing %}.
