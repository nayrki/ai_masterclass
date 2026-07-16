# Lesson 2.5 — Deployment & Edge Inference for Vision

**Section:** Computer Vision / Inspection · **Format:** concept-first, ~1 hour · **Status:** plan

## Objective
Take a working vision model to the factory floor: optimize it for edge hardware, hit line-speed
latency, and keep it trustworthy in production. The judgment lesson: a model that can't run at line
speed (or silently drifts) has zero value.

## Prerequisites / refresher
- Lessons 2.2–2.4 (the models we now need to deploy).

## Concept outline
1. **The deployment gap** — lab accuracy ≠ line value; latency, throughput, and reliability budgets.
2. **Model optimization** — quantization (INT8/FP16), pruning, distillation; the accuracy/speed
   tradeoff and how to measure it.
3. **Portable runtimes** — ONNX as the interchange; TensorRT/edge accelerators; CPU vs GPU vs NPU
   on the floor.
4. **The inspection pipeline** — capture → preprocess → infer → decide → log/actuate; where latency
   and failures hide; synchronization with line equipment.
5. **Monitoring & drift** — data drift, performance decay, when to alert/retrain; closing the loop.
6. **On-prem framing** — fully local edge deployment now; cloud for fleet monitoring/retraining as
   it comes online — design the pipeline so that's an add-on, not a rewrite.

## Offline demo plan
Offline demo: export a small model to ONNX, run quantized vs full inference, and benchmark latency
to show the tradeoff; plus a drift-monitoring metric sketch. Runs on CPU; no special hardware needed.

## Interview questions (do not reveal answers)
1. Your model is accurate but 4× too slow for the line. Walk through your optimization options in
   priority order and how you'd validate you didn't lose critical recall.
2. Design a monitoring scheme that catches silent accuracy decay *before* it ships bad parts.
3. Quantization drops defect recall by 3%. How do you decide whether that's acceptable?
4. (Stretch) Lay out an edge-now / cloud-later architecture where adding cloud monitoring requires
   no change to the on-line inspection path.

**Rubric:** Knowledge = optimization + runtime + monitoring. Creativity = latency/accuracy tradeoff
judgment and forward-compatible architecture. This lesson reviews the CV pillar — note retention.

## Logbook hook
Append Lesson 2.5 entry + a **section-2 synthesis** in the carry-forward summary to steer Section 3.
