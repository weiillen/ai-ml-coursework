# Lab 6 — Conditional DDPM on MNIST

A conditional Denoising Diffusion Probabilistic Model (DDPM) pipeline for generating MNIST digits from class labels.

## Work completed

- MNIST dataset and DataLoader setup
- linear diffusion-noise schedule
- forward diffusion process `q(x_t | x_0)`
- sinusoidal timestep embeddings
- label-conditioned compact UNet
- DDPM noise-prediction training objective
- reverse-process conditional sampling
- fine-tuning from provided pretrained weights
- generation of one image per label in `digits.csv`
- packaging of generated outputs for evaluation

## Files

- `Lab6 (1).ipynb` — original submitted notebook
- `Lab6_outputs_112006265.zip` — original generated-image submission archive

Course-provided `digits.csv`, pretrained DDPM weights, classifier weights, and reference diagram are not redistributed in this portfolio copy.
<img width="1152" height="732" alt="image (1)" src="https://github.com/user-attachments/assets/ed2a7f4f-0688-4bfa-a81b-b0f7f5a080af" />
