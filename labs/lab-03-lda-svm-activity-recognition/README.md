# Lab 3 — LDA & SVM Human Activity Recognition

Human-activity classification from high-dimensional wearable-sensor features using Linear Discriminant Analysis (LDA) and Support Vector Machines (SVM).

## Work completed

- group-wise train/validation splitting by subject
- two-class feature visualization
- LDA classification and decision-boundary analysis
- linear and RBF-kernel SVM classification
- whole-class classification workflow
- confusion-matrix/evaluation work
- generation of LDA and SVM prediction CSVs

## Files

- `Lab3.ipynb` — original submitted notebook
- `Lab3_part1.csv` — Part I prediction submission
- `Lab3_part2.csv` — Part II prediction submission

## Known limitations from grading feedback

The notebook is preserved exactly as submitted; the following issues are **documented, not corrected** in this archival copy:

1. `activity_id` was not removed during preprocessing. The grader identified it as a leakage feature, so the validation score was not a reliable estimate of generalization. This resulted in a 25-point deduction.
2. In the final LDA test-prediction step, the submitted code used:

   ```python
   part1_output = final_lda.fit(X2, y2).predict(X_test[selected_features])
   ```

   The grading feedback states that the final model should have used the full feature set/whole-data setup required by the assignment rather than only `selected_features`. This reduced test performance and resulted in a 20-point deduction.

The recorded final score for this submission was **55/100** (`100 - 25 - 20`). These notes are included for transparency and to preserve what was learned from the original submission.

The original `train.csv` and `test.csv` supplied for the lab are not redistributed in this portfolio copy.
