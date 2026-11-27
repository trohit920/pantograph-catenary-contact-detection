# Pantograph-Catenary Contact Point Detection: Design Note

**Status: design proposal. No implementation and no measured results are included.** This note describes how I designed a vision system to find and follow the point where a train's pantograph touches the overhead catenary wire. It was written in 2023 as the technical plan for an edge-deployed system; the code, data and trained models are not part of this repository.

## Problem

An electric train collects power through a pantograph pressed against the catenary (contact) wire. Monitoring the contact point from a roof-mounted camera helps detect arcing, wear and wire misalignment. The vision task is hard because:

- the contact point is tiny, often only a few pixels wide in a full-HD frame;
- lighting changes sharply: daylight, night, tunnels, glare, rain and snow;
- the wire can be partly hidden by structures, and at switching sections two wires are visible at once;
- the system has to run in real time on an embedded computer on the train.

## Proposed approach: coarse-to-fine detection plus tracking

```
camera stream --> frame --> [1] coarse detector: pantograph head region (YOLO)
                                        |
                                        v  crop + upscale
                             [2] fine detector: contact area inside the crop (YOLO)
                                        |
                                        v
                             [3] wire geometry: Canny edges + Hough lines in the contact area
                                 -> wire position and angle, two-wire (switching) cases
                                        |
                                        v
                             [4] tracking: KCF tracker on the contact area between detections
                                        |
                                        v
                             contact point (x, y) per frame, confidence, alerts
```

1. **Coarse stage.** A YOLO detector (first YOLOv5, later YOLOv8 in the revised plan) finds the pantograph head in the full frame. This region is large and easy to find, which narrows the search area.
2. **Fine stage.** The pantograph region is cropped, enlarged and passed to a second detector trained only on the contact area. Working on an enlarged crop is the standard way to make a small object visible to a detector without running the whole frame at high resolution.
3. **Wire geometry.** Inside the contact area, edge detection (Canny) and the Hough line transform estimate the wire line. The contact point is where the wire line meets the pantograph's carbon strip. When two wires appear (line switching), both lines are kept and the one touching the strip is chosen.
4. **Tracking.** A Kernelized Correlation Filter (KCF, OpenCV `TrackerKCF`) follows the contact area between detections. KCF learns from a single frame, adapts frame by frame and is cheap to run, so the detectors only need to run every few frames or when tracking confidence drops.

### Why these choices

- **YOLO family:** single-stage detectors give a good speed-accuracy trade-off on embedded GPUs. YOLOv8 was preferred in the revision for its anchor-free, decoupled head, which tends to help on small objects.
- **Two detection stages instead of one:** one high-resolution pass over every frame is too slow on the target device, while one low-resolution pass loses the contact point.
- **Classical geometry for the wire:** a thin, straight wire is described well by a line model; Hough lines are explainable and need no extra labelled data.
- **KCF instead of a deep tracker:** lower compute cost and no extra training; the detectors correct its drift.

## Target hardware

NVIDIA Jetson Xavier NX (384 CUDA cores, 48 Tensor cores, 21 TOPS). The plan aimed at about 30 frames per second with TensorRT-optimised detectors. This frame rate is a design target, not a measurement.

## Data plan

- Roof-camera video in day, night, tunnel and bad-weather conditions, including catenary switching sections.
- Two label sets: pantograph-head boxes (coarse) and contact-area boxes (fine).
- Hard cases to oversample: tunnel entrances (sudden exposure change), night with arcing glare, switching sections with two wires.

No images or videos are included in this repository; the footage used during planning was not mine to publish.

## Evaluation plan (not carried out here)

- Detection: mAP@0.5 and recall for both stages, reported separately for day, night and tunnel subsets.
- Contact point: pixel distance between predicted and labelled contact point; share of frames within a tolerance.
- System: end-to-end frames per second and latency on the Jetson device; tracking loss rate.

## Open risks

- Very small contact areas at long camera distances may need a higher-resolution or zoomed camera rather than a better model.
- Glare from arcing can saturate the image exactly when monitoring matters most; exposure control may matter as much as the model.
- Hough-based wire fitting can be confused by other straight structures (masts, tunnel edges) and needs restriction to the contact area.

## Local origin

Planning documents and reference images are kept privately on the author's machine in `rohit\Projects\Edge_and_CV_2022-24\pantograph`.
