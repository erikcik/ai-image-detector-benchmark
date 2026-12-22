# LinkedIn draft

I tested how SightEngine’s AI-image detector responded to image processing. In the public demo, a generated observatory image went from 98% to 86%, and a generated train image went from 98% to 92%. SightEngine still labeled both “Likely AI-generated.”

I also evaluated Upfit Image Fixer v2.0 in a separate API run on six new Nano Banana 3 images. The mean was 94.2% both before and after. Zero of the six crossed the study’s decision threshold.

These are small case studies from one day. They illustrate why it’s worth reporting both the score and the decision. The public repo includes the original demo screenshots, the files submitted to the demo, and a short report covering both runs.

https://github.com/erikcik/ai-image-detector-benchmark
