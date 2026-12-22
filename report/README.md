---
title: "SightEngine scores before and after image processing"
author: Eray Baydemir
date: December 22, 2026
geometry: margin=0.82in
fontsize: 11pt
---

# Abstract

We recorded scores before and after image processing in two small, same-day case studies of SightEngine's AI-image detector. In the public demo, the scores for two OpenAI-generated images fell by 12 and 6 percentage points, and both images kept the label “Likely AI-generated.” In a separate API run on six Nano Banana 3 images processed with Upfit Image Fixer v2.0, the mean score was 94.2% both before and after, and none crossed the study's decision threshold. The observed score changes did not affect classification in either run.

# Methods

Each comparison paired an original AI-generated image with its processed derivative. A pair shares the same scene, which makes the within-image comparison easier to interpret. All inputs were generated images. There were no authentic-photo controls.

**Public demo.** The testing set was a volcanic observatory and a Carpathian sleeper train generated with OpenAI's image tool. The original repository's `sebp` standard preset produced the derivatives. We submitted the four JPEGs to the public demo and transcribed the displayed scores and labels. The [public evidence archive](https://github.com/erikcik/ai-image-detector-benchmark#results) includes the submitted files, screenshots, and hashes.

**API run.** Upfit Image Fixer v2.0 processed six separately generated Nano Banana 3 images. The run recorded the API's `type.ai_generated` score once per original and processed file. For the summary, a decision change means crossing the study's 0.50 analysis threshold in either direction. This threshold was applied to the numeric responses by the study. SightEngine describes the API field as the model's confidence on a zero-to-one scale. [SightEngine API documentation](https://sightengine.com/docs/ai-generated-image-detection)

# Results

| Run | Image or group | Before | After | Decision changes |
|:----|:----------------|-------:|------:|-----------------:|
| Public demo | Volcanic observatory | 98% | 86% | 0 of 1 |
| Public demo | Carpathian sleeper train | 98% | 92% | 0 of 1 |
| API | Six Nano Banana 3 images, mean | 94.2% | 94.2% | 0 of 6 |

![The two public-demo scores fell. The mean API score was unchanged. The panels show different image sets and processors.](scores.png){width=95%}

In the API run, three scores rose and three fell. The absolute changes ranged from one to six percentage points. Both the unchanged average and the mixed individual directions matter. The average alone would hide the variation among images.

# Limits and implications

The sample sizes describe these case studies only. The two runs used different image sets, generators, processors, and scoring interfaces, so a difference between runs cannot isolate a processor effect. The API comparison is an aggregate from archived measurements. The public demo comparison has evidence for every submitted file.

The runs had no authentic-photo controls, so they cannot estimate false positives or overall accuracy. Both took place on one day, and a single reading per file cannot establish repeatability. Detector confidence also requires separate calibration evidence before it can be interpreted as an empirical probability of correctness. [Guo et al., ICML 2017](https://proceedings.mlr.press/v70/guo17a.html)

For detector evaluation, report raw score shifts alongside decision changes. In these observations, the biggest score movement was 12 percentage points while the demo still displayed the same label. A larger follow-up would use a shared test set, include authentic-photo controls and repeated measurements, and specify a decision threshold before collecting results.
