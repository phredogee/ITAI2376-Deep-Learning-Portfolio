# Midterm — Creating Images with Diffusion Models

**Course:** ITAI 2376 — Deep Learning  
**Student:** Alfredo C. Garza

## Assignment focus

Train and evaluate an image-generation diffusion workflow using MNIST and a U-Net-style noise-prediction model.

## Recorded experiment

| Measurement | Recorded result |
|---|---:|
| Training examples | 54,000 |
| Validation examples | 6,000 |
| Test examples | 10,000 |
| Trainable parameters | ~976,769 |
| Best validation noise MSE | 0.0426537 |
| Test noise MSE | 0.0421652 |

The experiment ran in a GPU-equipped Colab environment. Noise-prediction MSE is a technical measure of the denoising task, not a direct score for visual realism.

## What I learned

A diffusion model learns to reverse a process that adds noise to images. The U-Net structure predicts noise so the generative process can gradually recover image structure. Evaluation requires distinguishing numerical loss from the perceived quality of generated samples.

## Reflection

This was one of the course's most useful hands-on exercises. I moved from reading about image generation to training a model, checking its validation and test measurements, and comparing generated samples.

**Artifact status:** Results summarized from the course work. Original notebook, sample grids and submitted report not yet uploaded.
