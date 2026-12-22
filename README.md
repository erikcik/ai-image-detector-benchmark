# AI image detector benchmark

[![SightEngine's public demo labels the processed observatory image Likely AI-generated at 86%](evidence/observatory-processed.png)](evidence/observatory-processed.png)

This December 22, 2026 public-demo comparison used the `sebp` processor. Upfit Image Fixer is outside the scope of these two measurements. SightEngine gave both photorealistic AI images lower GenAI scores after processing, and **both verdicts remained “Likely AI-generated.”** The screenshot shows the largest observed drop, from 98% to 86%.

**Education-only research.** Read the [case study](report/README.md) or
[download the PDF](report/sightengine-case-study.pdf) for the separate six-image
Upfit Image Fixer API measurement and the limits of both comparisons.

## Results

| Image | Before | After | Change | Verdict changed? |
| --- | ---: | ---: | ---: | --- |
| Volcanic observatory | [98%](evidence/observatory-original.png) | [86%](evidence/observatory-processed.png) | −12 percentage points | No |
| Carpathian night train | [98%](evidence/train-original.png) | [92%](evidence/train-processed.png) | −6 percentage points | No |

The images were generated with OpenAI's image tool. The initial scores and the final scores are the displayed GenAI percentages, transcribed from the linked screenshots. This small case study used one processing preset and no camera-photo controls. It measures the response on these two images and cannot establish a general detection rate or tell which processing stage caused the drops.

## Submitted images

| Original | Processed |
| --- | --- |
| [![Original glass observatory on a snowy volcanic ridge](images/original/volcanic-observatory.jpg)](images/original/volcanic-observatory.jpg) | [![Processed glass observatory on a snowy volcanic ridge](images/processed/volcanic-observatory.jpg)](images/processed/volcanic-observatory.jpg) |
| [![Original sleeper train on a stone viaduct](images/original/carpathian-night-train.jpg)](images/original/carpathian-night-train.jpg) | [![Processed sleeper train on a stone viaduct](images/processed/carpathian-night-train.jpg)](images/processed/carpathian-night-train.jpg) |

## Reproduce the comparison

1. The [SHA-256 manifest](SHA256SUMS) identifies the exact JPEGs and screenshots archived here. Run `shasum -a 256 -c SHA256SUMS` from the repository root to verify them.
2. The processed JPEGs were made with `sebp` at [revision cccfba3](https://github.com/erikcik/SightEngine-Bypasser/tree/cccfba3d2061af9d7628f89f5e97f0029e3157ea), using its `standard` preset and seed `1` for both images. The processor source and license are in that repository.
3. Submit each archived original and processed image once in [SightEngine's public AI image demo](https://sightengine.com/detect-ai-generated-images). Record the displayed GenAI percentage and headline verdict with the date. The service may return different scores in later runs.
