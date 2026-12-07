# ITAI 2376 — Deep Learning Portfolio

**Student:** Alfredo C. Garza  
**Institution:** Houston City College  
**Term:** Fall 2026  
**Course:** ITAI 2376 — Deep Learning  
**Portfolio type:** Individual final-exam portfolio

## Overview

This portfolio brings together my major assignments, hands-on experiments, and reflections from Deep Learning. The course moved from comparing model-development frameworks and understanding neural-network architectures to explaining gradient descent, experimenting with diffusion models, and building an intelligent decision-support agent.

Some original coursework files are not yet uploaded here. The module folders currently contain documented summaries and places to add the original submissions. They should not be mistaken for the original graded artifacts.

## Portfolio map

| Folder | Topic | What I learned |
|---|---|---|
| [01-Keras-vs-FastAI](01-Keras-vs-FastAI/) | A02: framework comparison | Choosing abstractions and training workflows |
| [02-Neural-Network-Zoo](02-Neural-Network-Zoo/) | A03: neural-network architectures | Different architectures solve different kinds of problems |
| [03-Gradient-Descent](03-Gradient-Descent/) | A04: explaining gradient descent | How models improve through iterative error reduction |
| [04-Midterm-Diffusion-Models](04-Midterm-Diffusion-Models/) | Midterm: diffusion image generation | Noise prediction, U-Net and evaluation |
| [05-Final-Intelligent-Agent](05-Final-Intelligent-Agent/) | Final: intelligent agent | Planning, tool use, constraints, memory and feedback |
| [06-Learning-Resources](06-Learning-Resources/) | Articles, videos and references | Connecting course concepts to documentation and research |
| [07-Course-Reflections](07-Course-Reflections/) | Personal reflections | Lessons, challenges and next steps |
| [presentation](presentation/) | Final-exam presentation | Portfolio highlights and GitHub link |

## Featured work

### Diffusion-model midterm
I worked with an MNIST image-generation exercise using a U-Net-style noise predictor. Recorded experiment figures include 54,000 training, 6,000 validation and 10,000 test images; approximately 976,769 trainable parameters; and test noise-prediction MSE of **0.0421652**. This MSE measures noise prediction, not image realism.

### Final intelligent agent
The GridironGPT intelligent agent interprets requests through a local Ollama-hosted language model and uses a constrained optimizer to produce synthetic DraftKings-style lineups. It also records human acceptance or rejection and adapts its optimization strategy with an epsilon-greedy policy. The project passed **10 automated regression tests**; its synthetic demonstration should not be described as a real-world fantasy prediction benchmark.

- [Final agent source and documentation](https://github.com/phredogee/GridironGPT/tree/deep-learning-final/gridiron_gpt/gridiron_streamlit_demo/intelligent_agent)
- [Final agent commit](https://github.com/phredogee/GridironGPT/commit/f64c7398)

## Repository status and attribution

Module summaries in this repository describe my coursework and observed results. Original assignment files will be added where available. The final agent's implementation remains in the linked GridironGPT repository; that repository is the authoritative source for its code.

The course portfolio presentation is under `presentation/`. Any third-party diagrams, articles, videos or images added to this repository should include a source link and attribution.
