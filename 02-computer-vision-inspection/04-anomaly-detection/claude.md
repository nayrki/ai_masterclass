# Lesson 2.4 — Anomaly Detection & Unsupervised Inspection

**Section:** Computer Vision / Inspection · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Solve the most common real inspection problem: you have lots of "good" examples and almost no
labeled defects. Learn unsupervised / one-class approaches that learn *normal* and flag deviations.

## Prerequisites / refresher
- Lessons 2.2–2.3 (supervised limits under scarcity; this lesson removes the label requirement).

## Concept outline
1. **The framing flip** — model "normal," score deviation; why this fits manufacturing where defects
   are rare, varied, and unlabeled.
2. **Approaches** — autoencoder reconstruction error; embedding/memory methods (PatchCore-style)
   using pretrained features; tradeoffs in speed, data, and explainability.
3. **Scoring & thresholds** — turning anomaly scores into pass/fail; setting thresholds with
   almost no defect data; anomaly localization (heatmaps).
4. **Validation without labels** — how to gain confidence when you can't build a normal test set;
   the few defects you *do* have as a precious validation set.
5. **Drift** — normal shifts over time (new lots, lighting); detecting and re-baselining.
6. **On-prem framing** — pretrained-feature methods need no training and run local; cloud optional later.

## Offline demo plan
Offline autoencoder-style anomaly demo on synthetic "normal vs anomalous" data: reconstruction-error
scoring, threshold selection, and a localization heatmap concept. No large dataset/model download.

## Interview questions (do not reveal answers)
1. You have 10,000 good images and 3 defects (all different kinds). Design an inspection system and
   justify why supervised classification is the wrong starting point.
2. With essentially no labeled defects, how do you set and defend your pass/fail threshold?
3. Two weeks in, false rejects spike. What changed, how do you detect it, and what do you do?
4. (Stretch) When would you combine an anomaly detector with a supervised classifier, and in what order?

**Rubric:** Knowledge = one-class/anomaly mechanics + thresholding. Creativity = validation and
drift handling without labels. Probe answers that quietly assume a labeled defect set exists.

## Logbook hook
Append Lesson 2.4 entry: comfort with unlabeled/one-class framing and threshold defense.
