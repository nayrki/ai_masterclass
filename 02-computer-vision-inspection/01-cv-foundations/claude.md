# Lesson 2.1 — CV Foundations: Classical vs Deep Learning

**Section:** Computer Vision / Inspection · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Re-ground how computers represent and process images, and develop the key engineering judgment for
the factory floor: **when classical CV beats deep learning** and vice versa.

## Prerequisites / refresher
- Comfort with arrays/Python. No prior CV needed; we rebuild from pixels.

## Concept outline
1. **Images as data** — pixels, channels, resolution, color spaces; what a camera actually hands you.
2. **Classical CV toolkit** — thresholding, filtering, edges, morphology, blob/contour analysis;
   why these are fast, explainable, and deterministic.
3. **When classical wins** — controlled lighting, fixed geometry, measurable features, tiny data,
   need for auditability; cost and latency on edge hardware.
4. **What deep learning adds** — learned features for variability classical rules can't encode;
   the data and compute it demands.
5. **The decision lens** — a checklist for choosing per inspection task; hybrid pipelines
   (classical pre-processing feeding a model).
6. **Manufacturing framing** — lighting/fixturing as the highest-leverage variables; "fix the
   imaging before you fix the algorithm."

## Offline demo plan
A small offline script on sample/synthetic images: classical pipeline (threshold→morphology→contour
measurement) detecting a simple "defect," with timing — illustrating speed/explainability. No model
download. Real images/datasets introduced in later lessons.

## Interview questions (do not reveal answers)
1. A new part has occasional scratches under consistent lighting on a fixed fixture. Classical or
   deep learning? Defend the choice and name what would flip your decision.
2. Your classical inspection works in the lab and fails on the line. List the imaging-side causes
   before touching the algorithm.
3. Where would a hybrid classical+DL pipeline beat either alone?
4. (Stretch) An auditor demands you explain every reject decision. How does that constrain your design?

**Rubric:** Knowledge = image representation + classical toolkit. Creativity = decision-making and
recognizing imaging/lighting as the real lever. Probe "just use a neural net" reflexes.

## Logbook hook
Append Lesson 2.1 entry: did they weigh explainability, data cost, and imaging conditions, not just accuracy?
