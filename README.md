# Generative AI Models

This repository contains my personal work and learning journey through various Generative AI models. I have implemented and experimented with different architectures to understand how they generate new data.

## Projects Overview

### 1. AutoEncoders
Located in `AutoEncoders/`
- **AutoEncoder.ipynb**: Implementation of a standard AutoEncoder using PyTorch. Trained on the **FashionMNIST** dataset to learn compressed representations of images.
- **VAE.ipynb**: Implementation of a Variational AutoEncoder (VAE). This extends the standard AE by introducing a probabilistic latent space, allowing for better generation of new samples. Also trained on **FashionMNIST**.

### 2. AutoRegressive Models
Located in `AutoRegressive/`
- **AR.ipynb**: Exploration of AutoRegressive models, specifically implementing a PixelCNN-style architecture with Masked Convolutions. This model generates images pixel by pixel. Trained on **FashionMNIST**.

### 3. Diffusion Models
Located in `DiffusionModels/`
- **CDT.ipynb**: Context Diffusion Training. Implements a `ContextUnet` for conditional diffusion, allowing control over the generated output based on context labels.
- **DDIM_train.ipynb**: Training a Denoising Diffusion Implicit Model (DDIM) on a custom **Sprites** dataset.
- **DDPM_pre_trained.ipynb**: Experiments with a pre-trained Denoising Diffusion Probabilistic Model (DDPM), focusing on the sampling process and understanding the noise schedule.

### 4. Energy Based Models (EBM)
Located in `EnergyBased/`
- **EBM.ipynb**: Implementation of a Joint Energy-based Model (JEM). This model learns an energy function that assigns low energy to real data and high energy to fake data. It can be used for both generation and classification. Trained on **FashionMNIST**.

### 5. Flow Based Models
Located in `FlowBased/`
- **FBM.ipynb**: Implementation of Normalizing Flows using Coupling Layers (RealNVP architecture). This model learns an invertible mapping between a simple distribution and the complex data distribution. Tested on the **Two Moons** dataset from sklearn.

## Acknowledgements

A special thank you to **arthur-75** for being my teacher and guiding me through these complex topics!
