# PyTorch MNIST - ANN

Handwritten digit classification using PyTorch and Artificial Neural Networks (ANN).

## Project Overview

This project implements an Artificial Neural Network (ANN) using PyTorch to classify handwritten digits (0-9) from the MNIST dataset.

## Technologies

- Python
- PyTorch
- Torchvision
- Matplotlib
- Google Colab

## Dataset

The project uses the MNIST dataset:

- 60,000 training images
- 10,000 test images
- Image size: 28x28 pixels
- 10 classes (digits 0-9)

## Model Architecture

The ANN consists of:

- Flatten layer
- Fully Connected Layer 1: 784 → 128 neurons
- ReLU activation
- Fully Connected Layer 2: 128 → 64 neurons
- ReLU activation
- Output Layer: 64 → 10 neurons

## Training Configuration

- Optimizer: Adam
- Learning Rate: 0.001
- Loss Function: CrossEntropyLoss
- Epochs: 10
- Batch Size: 64

## Results

- Test Accuracy: **97.40%**
- Final Training Loss: **0.053**

## Project Steps

- [x] Data Loading
- [x] Data Visualization
- [x] ANN Model Definition
- [x] Model Training
- [x] Model Evaluation

## Environment

Developed using Google Colab.

## Project Structure

```text
pytorch-mnist-ann/
├── MNIST_ANN.ipynb
└── README.md
```
