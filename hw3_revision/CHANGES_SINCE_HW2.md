# Changes Since HW2

This revision preserves the original paper title and research question while strengthening the evaluation, reporting, and limitations.

## Experimental additions
1. Expanded the HANS evaluation from 300 to 900 stratified examples, with 30 examples per subcase across 30 subcases.
2. Added paired P3-versus-P4 comparisons with confidence intervals, discordant-pair counts, and exact McNemar tests, together with a power/sensitivity analysis.
3. Repeated the 900-item 3B evaluation with a 256-token generation limit to investigate truncation and invalid outputs.
4. Added an exploratory passive-specific P3 prompt evaluation on 60 passive examples.

## Analysis and reporting revisions
5. Reported both heuristic-consistent and heuristic-conflicting performance, label prediction rates, and balanced accuracy rather than relying on one aggregate score.
6. Added post-hoc signal-detection analysis separating discrimination from response criterion, using the final 256-token run.
7. Added subcase-level analysis and clarified that the model is near ceiling on lexical-overlap conflicting items; consequently, the benchmark provides limited evidence about reducing that particular heuristic for this model.
8. Revised the Abstract, Introduction, Results, Discussion, and Limitations to avoid overstating prompt effects and to distinguish confirmatory from exploratory findings.

## Human validation and documentation
9. Added independent human annotation of 45 P3 explanations by two evaluators, with item-level agreement and Cohen's kappa reported separately for grammatical-role judgments and explanation–label consistency.
10. Added the HANS MIT licence statement, an expanded AI-use statement, author-verification details, and a reviewer-by-reviewer revision summary.

## Remaining limitations
The planned prompt-paraphrase robustness experiment was not conducted, and the human annotation sample contains 45 rather than the planned 100 items. The passive-specific analysis is exploratory. These deviations are disclosed rather than presented as completed experiments.

For exact numerical results, tables, confidence intervals, and the full methods, consult the revised paper PDF and the accompanying complete Code Archive ZIP submitted with the assignment.
