# Applied AI & Machine Learning Labs

A portfolio-oriented collection of coursework implementations covering classical regression and classification, neural networks, and conditional diffusion models.

The submitted notebooks and prediction artifacts are preserved **exactly as originally submitted**. This repository only reorganizes the work and adds documentation around it; the implementation itself has not been refactored or corrected.

## Labs

| Lab | Topic | Main methods | Artifacts |
|---|---|---|---|
| [Lab 1](./labs/lab-01-regression/) | Used-car price prediction | preprocessing pipelines, linear regression, polynomial features, Ridge regression | notebook + basic/advanced predictions |
| [Lab 2](./labs/lab-02-decision-tree-random-forest/) | Diabetes classification | imputation, decision trees, random forests, hyperparameter search | notebook + two prediction files |
| [Lab 3](./labs/lab-03-lda-svm-activity-recognition/) | Human activity recognition | group-wise splitting, LDA, linear/RBF SVM, visualization | notebook + LDA/SVM predictions |
| [Lab 4](./labs/lab-04-neural-network-classification/) | Mobile-phone price-level classification | preprocessing, PyTorch Dataset/DataLoader, fully connected neural network | notebook + predictions |
| [Lab 6](./labs/lab-06-conditional-ddpm/) | Conditional MNIST generation | DDPM forward/reverse process, time/label conditioning, conditional UNet, fine-tuning | notebook + generated-image submission |

## What this collection shows

- end-to-end preprocessing and model pipelines
- classical supervised learning and model selection
- subject-aware validation for grouped sensor data
- PyTorch data/model training workflows
- generative modeling with a conditional DDPM
- generation of submission-ready prediction/output artifacts

## Repository policy

This is an archival portfolio copy of my submitted coursework. The original notebook code is intentionally left unchanged, including limitations present in the submitted versions. Any known issue that materially affected a submission is documented in that lab's README rather than silently fixed.

Course-provided raw datasets and pretrained weights are not redistributed here. In particular, the Lab 3 training dataset is hundreds of megabytes and exceeds normal GitHub file limits. See [`OMITTED_ASSETS.md`](./OMITTED_ASSETS.md) for the excluded inputs.

For integrity checking, [`ORIGINAL_FILE_MANIFEST.tsv`](./ORIGINAL_FILE_MANIFEST.tsv) records SHA-256 hashes of every preserved submitted artifact.
