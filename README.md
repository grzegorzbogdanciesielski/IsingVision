# IsingVision: ViT for Temperature Prediction

This project features a **Vision Transformer (ViT)** model adapted for regression to predict the temperature of 2D square Ising model systems.

## Project Overview
The core of this project is a modified `google/vit-base-patch16-224` architecture from Hugging Face, trained to estimate temperatures within the range of **1.0 to 3.5**. The model analyzes Ising states (224 x 224 square matrices of $+1$ and $-1$ spins - generated using the **Monte Carlo (Metropolis algorithm)** method.

### Key Features:
* **ML Temperature Prediction:** Predicts physical property (temperature) directly from visual spin configuration.
* **Modified Architecture:** Replaces the standard ViT classifier with a multi-layer perceptron for scalar output.
* **Interactive:** Includes a Python generator that creates Ising states at provided temperatures and calculates physical observables like Magnetization and Energy.

### Required Python Libraries:
* **PyTorch**
* **Transformers**
* **NumPy**
* **Matplotlib**
* **Numba**
