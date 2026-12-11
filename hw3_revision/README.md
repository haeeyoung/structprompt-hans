# HW3 Revision Materials

This directory documents the HW3 revision of **Does Structure-Aware Prompting Reduce Shortcut Reliance in Natural Language Inference?** The paper title is unchanged.

## What changed since HW2
- Expanded the main evaluation from 300 to 900 stratified HANS items (30 examples in each of 30 subcases) for Qwen2.5-3B-Instruct.
- Added the paired P3-versus-P4 analysis, confidence intervals, exact McNemar tests, and a power/sensitivity analysis.
- Re-ran the 900-item evaluation with `max_new_tokens=256` and reported the generation-limit/invalid-output check.
- Added an exploratory 60-item passive-specific P3 experiment.
- Added analysis of heuristic-consistent and heuristic-conflicting subsets, label prediction rates, and post-hoc signal-detection measures.
- Added independent human annotation of 45 P3 explanations by two evaluators and inter-annotator agreement analysis.
- Revised the Abstract, Introduction, Results, Discussion, Limitations, appendices, and reviewer-response summary to distinguish supported findings from exploratory results and unresolved limitations.
- Added the HANS MIT licence statement and expanded the AI-use / author-verification disclosure.

## Main findings documented in the revised paper
- In the final 256-token 900-item run, P3 obtains 79.4% overall accuracy and P4 obtains 73.6%.
- P3's overall advantage is concentrated on heuristic-consistent items; it does not show a reliable advantage on heuristic-conflicting items.
- Increasing the generation limit removes the observed P3 truncation/invalid-output issue in the final 3B run.
- The passive-specific prompt does not improve accuracy on the 60 sampled passive items and is treated as exploratory.
- Human agreement is reported separately for grammatical-role judgments and explanation–label consistency; the latter kappa is interpreted cautiously because one evaluator used a constant label.

## Reproduction and submitted artifacts
The accompanying course submission includes:
- the complete Overleaf project ZIP and compiled PDF;
- the Code Archive ZIP with the Colab notebooks, archived experiment outputs, analysis materials, and the two human annotation CSVs.

The GitHub repository is the canonical source-code landing page. The downloadable Code Archive supplied with the course submission is the complete snapshot of the experiment artifacts. Do not interpret this README alone as a claim that every binary result archive is stored in GitHub.

## Important run distinctions
- The earlier 900-item 128-token run documents the generation-limit issue.
- Final 3B results and post-hoc signal-detection analysis refer to the 900-item 256-token rerun.
- The passive-specific experiment has 60 examples and is exploratory.
- The two human annotation files are independent human judgments and are distinct from the earlier AI-generated annotations.
