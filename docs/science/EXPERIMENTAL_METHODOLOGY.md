# Experimental methodology
1. Establish reference fixtures: p=0, .5, 1; symmetry; range; invalid values; multiclass uniform and deterministic cases; cross-language parity.
2. Build annotated Spanish developer-intent dataset with distinct hypotheses and ambiguity categories; separate train, calibration and held-out test sets, prevent leakage.
3. Compare deterministic baseline and local SLM candidates with fixed versions, prompts, hardware and seeds where supported.
4. Record hypothesis coverage, classification accuracy, Brier score, log loss, calibration curves, ECE with bin specification, selective risk/coverage and clarification utility.
5. Measure latency and memory; report uncertainty intervals where applicable. Test OOD and missing-hypothesis cases.
6. Calibrate only on calibration set; choose thresholds before final held-out evaluation, document cost of wrong answers and unnecessary clarification.
7. Keep experimental engine disabled for production decisions until reviewed and explicitly approved. No claim of semantic correctness from entropy alone.

Artifacts go in training/evaluation/entropy, training/benchmarks/uncertainty and training/experiments/semantic_entropy. No experiments executed in this documentation/scaffolding commit.
