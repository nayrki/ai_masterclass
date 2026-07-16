# Lesson 2.3 — Object Detection & Segmentation

**Section:** Computer Vision / Inspection · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Move from "is there a defect?" (classification) to "*where* and *how big*?" — object detection and
segmentation for part localization, counting, and measurement — and understand the annotation cost
that dominates these projects.

## Prerequisites / refresher
- Lesson 2.2 (CNNs, transfer learning, metrics).

## Concept outline
1. **Three questions** — classification vs detection (boxes) vs segmentation (pixel masks); pick by
   what the inspection decision actually needs.
2. **Detection** — the YOLO family at a conceptual level; anchors/grids, real-time tradeoffs,
   detection metrics (IoU, mAP).
3. **Segmentation** — semantic vs instance; the SAM family and promptable/zero-shot segmentation;
   when masks are worth the cost.
4. **Measurement** — turning masks/boxes into physical dimensions; calibration, pixel-to-mm,
   where measurement error creeps in.
5. **Annotation strategy** — the real bottleneck: labeling cost, label quality, active learning,
   leveraging foundation models to bootstrap labels.
6. **On-prem framing** — local inference for line speed; cloud for large training/annotation later.

## Offline demo plan
Conceptual walkthrough + offline geometry demo: convert sample masks/boxes into measurements with
pixel-to-mm calibration and show error sources. Inference shown as a runnable-when-weights-available
stub. No large model/dataset download.

## Interview questions (do not reveal answers)
1. You must verify 3 features are present *and* measure one to ±0.1 mm at line speed. Which
   technique(s), and where does measurement error come from?
2. Annotating masks for your defect types will take months. How do you cut that cost without
   gutting quality?
3. Detection mAP looks great but the line still passes bad parts. Give plausible disconnects.
4. (Stretch) When would you reach for a promptable foundation model (SAM-style) over training a
   custom detector — and what's the risk?

**Rubric:** Knowledge = task selection + detection/segmentation mechanics. Creativity = annotation
strategy and measurement-error reasoning. Probe answers that ignore labeling cost.

## Logbook hook
Append Lesson 2.3 entry: did they match technique to the decision and confront annotation cost head-on?
