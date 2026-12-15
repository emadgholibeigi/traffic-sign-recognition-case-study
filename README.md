# Traffic Sign Recognition — Project Case Study

An anonymized, code-free portfolio case study of a traffic-sign recognition pipeline. The repository contains selected, cropped output examples from the project report and a concise summary of the documented evaluation results. Implementation details and project materials that are not suitable for public release are intentionally omitted.

## Project overview

The documented system uses a two-stage pipeline:

1. A YOLO-based detector locates traffic signs in an image or video frame.
2. Detected regions are cropped and classified by a MobileNetV3-Large model.

The project materials also document classifier export and CPU inference optimization experiments.

## Selected output examples

The following examples are taken from the project report. They show detected signs and the corresponding class labels. The detection-output image is cropped to remove surrounding roadway context and vehicle-identifying details.

![Two traffic-sign detection outputs from the project report](assets/detection-outputs-from-report.jpg)

### Challenging visibility conditions

These two difficult-visibility examples are reproduced from page 39 of the project report. They illustrate snow-like obstruction and strong glare; they are input-scene examples, not model detections or evaluation results.

![Road scene obscured by a snow-like effect, from the project report](assets/snow-obscured-road-from-report.jpg)

![Road scene with strong glare and reduced visibility, from the project report](assets/glare-obscured-road-from-report.jpg)

## Documented evaluation snapshots

The figures below come from separate local evaluation runs. They are reported independently and should not be read as a single end-to-end benchmark.

### Classifier

- Accuracy: **94.86%**
- Macro F1: **94.61%**

### Detector validation

- Precision: **97.24%**
- Recall: **81.82%**
- mAP@0.50: **90.61%**
- mAP@0.50:0.95: **68.93%**
- Reported speed: **16.93 FPS** on the documented validation run

### Local video and optimization experiments

- Optimized local laptop run: **4,369 frames** processed in **238.42 seconds** (approximately **18.32 FPS**) on the documented video segment.
- Baseline-to-optimized top-1 agreement: **99.92%** across **5,020 matched detections**.
- Dynamic-quantization parity: **199 of 200 calibration crops (99.5%)** matched the FP32 classifier output. This is a parity check on calibration crops, not a test-set accuracy result.

These values describe distinct experiments and environments. No Raspberry Pi benchmark or combined end-to-end score is claimed here.

## Scope and availability

This repository is a presentation-only case study. It does not contain source code, model weights, datasets, raw video, or the full project report. The output image is a cropped excerpt from the report; the report itself is not included.
