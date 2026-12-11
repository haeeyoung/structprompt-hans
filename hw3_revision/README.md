# HW3 Revision Materials

This directory documents the HW3 revision of **Does Structure-Aware Prompting Reduce Shortcut Reliance in Natural Language Inference?** The original paper title is unchanged.

## What changed since HW2
- Expanded the HANS evaluation from 300 to 900 stratified items (30 examples per each of 30 subcases) for Qwen2.5-3B-Instruct.
- Added paired P3-versus-P4 comparisons, confidence intervals, exact McNemar tests, and power/sensitivity analysis.
- Re-ran the 900-item evaluation with a 256-token generation limit and added an exploratory 60-item passive-specific P3 experiment.
- Added subcase, label-rate, balanced-accuracy, and post-hoc signal-detection analyses.
- Added independent human annotation of 45 P3 explanations by two evaluators.
- Revised the paper's Abstract, Introduction, Results, Discussion, Limitations, appendices, and reviewer-response summary.

## Files available in this directory
- `human_annotation_1.csv`: first independent human evaluator's 45-item annotation.
- `human_annotation_2.csv`: second independent human evaluator's 45-item annotation.
- `CHANGES_SINCE_HW2.md`: detailed revision log.

## Reproduction notebooks and complete outputs
The Colab notebooks (`colab_run_hw3_900.ipynb` and `colab_run_hw3_B.ipynb`), raw prediction archives, and full experiment snapshot are included in the Code Archive ZIP submitted with the assignment. They are not currently stored as files in this GitHub directory. The original repository contains the shared implementation code and analysis scripts.

## Run distinctions
- The 900-item 128-token run documents the earlier generation-limit issue.
- Final 3B results and post-hoc signal-detection analysis refer to the 900-item 256-token rerun.
- The passive-specific experiment contains 60 examples and is exploratory.
- The two CSV files contain independent human judgments and are distinct from the earlier AI-generated annotation sheet.

## Main reported pattern
In the final 256-token 900-item run, P3 achieves 79.4% overall accuracy and P4 achieves 73.6%. P3's overall advantage is concentrated on heuristic-consistent items; it does not show a reliable advantage on heuristic-conflicting items. The paper discusses this distinction and the benchmark's limited ability to test lexical-overlap shortcut reduction for this model.
