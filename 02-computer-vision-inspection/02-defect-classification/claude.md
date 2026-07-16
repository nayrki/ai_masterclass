# Lesson 2.2 — Defect Detection & Classification

**Section:** Computer Vision / Inspection · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Understand how CNN-based classification works for defect detection and, critically, how to make it
work in the **data-scarce, imbalanced** regime that real manufacturing inspection lives in.

## Prerequisites / refresher
- Lesson 2.1 (classical vs DL decision; when learned features earn their cost).

## Concept outline
1. **CNNs at arm's length** — convolution as learned feature detectors, hierarchy of features,
   what the network "sees."
2. **Transfer learning** — why pretrained backbones make small-data inspection feasible;
   fine-tune vs feature-extract.
3. **The data-scarcity reality** — few defect examples, heavy class imbalance; augmentation,
   sampling, synthetic data, and their limits.
4. **Metrics that matter** — accuracy is a trap with imbalance; precision/recall, the cost of a
   missed defect vs a false reject, choosing the operating threshold.
5. **Trust & explainability** — saliency/Grad-CAM to sanity-check what the model keys on;
   catching "right answer, wrong reason."
6. **On-prem framing** — training/inference on local GPUs; cloud for larger training runs later.

## Offline demo plan
Conceptual transfer-learning walkthrough with a runnable-when-data-available training stub plus an
offline metrics/threshold analysis on synthetic confusion data (showing why accuracy misleads under
imbalance). No large dataset download required.

## Interview questions (do not reveal answers)
1. You have 5,000 good parts and 40 defective ones. Design a workable classifier and justify every
   choice that addresses the imbalance.
2. The model hits 99% accuracy and management is thrilled. Why might you *not* be?
3. Grad-CAM shows the model focuses on the conveyor belt, not the part. What happened and how do you fix it?
4. (Stretch) The cost of a missed crack is catastrophic; false rejects are merely annoying. How does
   that reshape training, thresholding, and deployment?

**Rubric:** Knowledge = transfer learning + correct metrics under imbalance. Creativity = data-scarcity
strategy and cost-sensitive design. Probe any use of raw accuracy as the headline metric.

## Logbook hook
Append Lesson 2.2 entry: did they reason about imbalance, error costs, and "right reason" verification?
