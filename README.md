# AI-Based Handwritten Digit Generation Using GANs

## Project Overview

This project implements a Generative Adversarial Network (GAN) using TensorFlow and Keras to generate synthetic handwritten digit images similar to the MNIST dataset.

The GAN consists of two neural networks: a Generator that creates synthetic images from random noise and a Discriminator that distinguishes real images from generated images.

## Objectives

- Understand Generative AI and GAN architecture.
- Load and preprocess the MNIST dataset.
- Build Generator and Discriminator networks.
- Implement adversarial training.
- Generate synthetic handwritten digit images.
- Visualize and analyze training loss curves.

## Dataset

**MNIST Handwritten Digit Dataset**

- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 × 28
- Image type: Grayscale
- Pixel normalization: [-1, 1]

The dataset is loaded directly using TensorFlow/Keras.

## Technologies Used

- Python
- TensorFlow 2.x
- Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## GAN Architecture

### 1. Generator

The Generator takes a 100-dimensional random noise vector and produces a 28 × 28 grayscale image.

Architecture:

- Dense
- BatchNormalization
- LeakyReLU
- Reshape
- Conv2DTranspose
- BatchNormalization
- LeakyReLU
- Conv2DTranspose
- BatchNormalization
- LeakyReLU
- Conv2DTranspose with Tanh activation

### 2. Discriminator

The Discriminator classifies images as real or fake.

Architecture:

- Conv2D
- LeakyReLU
- Dropout
- Conv2D
- LeakyReLU
- Dropout
- Flatten
- Dense with Sigmoid activation

## Model Training

The GAN was trained using adversarial learning.

| Parameter | Value |
|---|---|
| Epochs | 20 |
| Batch Size | 256 |
| Noise Dimension | 100 |
| Loss Function | Binary Cross-Entropy |
| Optimizer | Adam |
| Learning Rate | 0.0002 |
| Beta 1 | 0.5 |

### Training Results

| Metric | Final Value |
|---|---:|
| Generator Loss | 0.7551 |
| Discriminator Loss | 1.3630 |

Both networks completed 20 epochs of training.

## Project Outputs

### Generated Handwritten Digits

Generated images are saved in:

`generated_images/generated_digits.png`

### Training Loss Curves

Generator and Discriminator loss curves are saved in:

`outputs/gan_loss_curves.png`

## Project Structure

```text
GAN_Handwritten_Digit_Generation/
│
├── gan_handwritten_digits.ipynb
├── generated_images/
│   └── generated_digits.png
├── outputs/
│   └── gan_loss_curves.png
├── generator.keras
├── discriminator.keras
├── requirements.txt
└── README.md
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd GAN_Handwritten_Digit_Generation
```

### 3. Create a virtual environment

```bash
python -m venv myvenv
```

### 4. Activate the environment

