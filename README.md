# CNN from Scratch on CIFAR-10

## Project Overview

This project is Checkpoint Project #3 from my Computer Vision learning roadmap.

The goal of this project is to build, train, evaluate, and visualize a Convolutional Neural Network from scratch using PyTorch.

The model is trained on the CIFAR-10 dataset and classifies small RGB images into 10 categories:

* airplane
* automobile
* bird
* cat
* deer
* dog
* frog
* horse
* ship
* truck

This project does not use pretrained models. The CNN architecture is implemented manually with PyTorch layers.

---

## Dataset

Dataset: CIFAR-10
Source: Hugging Face Datasets
Image size: 32x32 pixels
Channels: 3 RGB channels
Number of classes: 10
Training images: 50,000
Test images: 10,000

The dataset is loaded using:

```python
from datasets import load_dataset

dataset = load_dataset("uoft-cs/cifar10")
```

A custom PyTorch Dataset wrapper is used to connect the Hugging Face dataset with PyTorch DataLoader.

---

## Project Structure

```text
checkpoint_3_cnn_from_scratch_cifar10.ipynb
cnn_from_scratch_cifar10.pth
README.md
```

---

## Model Architecture

The CNN was built from scratch using PyTorch.

Input image shape:

```text
[batch_size, 3, 32, 32]
```

The model contains three convolutional blocks.

### Conv Block 1

```text
Conv2d: 3 → 32 channels
BatchNorm2d
ReLU
Conv2d: 32 → 32 channels
BatchNorm2d
ReLU
MaxPool2d
```

Output shape after pooling:

```text
[batch_size, 32, 16, 16]
```

### Conv Block 2

```text
Conv2d: 32 → 64 channels
BatchNorm2d
ReLU
Conv2d: 64 → 64 channels
BatchNorm2d
ReLU
MaxPool2d
```

Output shape after pooling:

```text
[batch_size, 64, 8, 8]
```

### Conv Block 3

```text
Conv2d: 64 → 128 channels
BatchNorm2d
ReLU
Conv2d: 128 → 128 channels
BatchNorm2d
ReLU
MaxPool2d
```

Output shape after pooling:

```text
[batch_size, 128, 4, 4]
```

The classifier part:

```text
Flatten
Linear
ReLU
Dropout
Linear
```

Final output shape:

```text
[batch_size, 10]
```

Each output value represents a raw logit for one CIFAR-10 class.

---

## Training Setup

The model was trained using:

* Loss function: CrossEntropyLoss
* Optimizer: Adam
* Learning rate: 0.001
* Batch size: 64
* Number of epochs: 10
* Data augmentation:

  * RandomHorizontalFlip
  * RandomCrop
* Normalization using CIFAR-10 mean and standard deviation

---

## Results

Final test performance:

```text
Final Test Loss: 0.5136
Final Test Accuracy: 0.8248
Final Test Accuracy (%): 82.48%
```

The model achieved 82.48% test accuracy on CIFAR-10.

This is a strong result for a CNN trained from scratch without using pretrained models.

---

## Visualizations

The notebook includes:

* training loss curve
* test loss curve
* training accuracy curve
* test accuracy curve
* prediction visualization with predicted and true labels

Correct predictions are displayed in green.
Wrong predictions are displayed in red.

---

## What I Learned

In this project, I learned how to build a full image classification pipeline using PyTorch:

```text
Dataset → DataLoader → CNN Model → Training Loop → Evaluation → Visualization → Model Saving
```

Main concepts practiced:

* loading image datasets
* creating a custom PyTorch Dataset wrapper
* using DataLoader
* building CNN architectures from scratch
* using convolutional layers
* using batch normalization
* using max pooling
* using dropout for regularization
* training and evaluating a model
* visualizing predictions
* saving a trained model

---

## Conclusion

This project demonstrates a complete computer vision classification workflow using a custom CNN architecture.

The model successfully learned visual patterns from CIFAR-10 images and achieved 82.48% test accuracy.

This checkpoint project helped me understand how CNNs process images through convolutional feature extraction, spatial downsampling, and final classification with fully connected layers.
