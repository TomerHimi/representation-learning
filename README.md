# Representation Learning

## Overview

A comparative implementation and evaluation of self-supervised SimCLR and supervised ImageNet-pretrained ResNet50 models for image classification on the STL-10 dataset.

## Methodology

- Loading pretrained SimCLR ResNet50 and supervised ImageNet-pretrained ResNet50 encoders.
- Replacing the original classification layers with fully connected heads for 10-class classification.
- Fine-tuning both encoder-classifier models on labeled STL-10 training data using Adam and StepLR.
- A separate validation split for model selection and restoration of the best-performing model weights.
- Evaluating and comparing classification accuracy on the held-out test set.

## Usage

## Usage

- Download the pretrained SimCLR checkpoint according to the instructions in [`checkpoints/instructions.md`](checkpoints/instructions.md) and place it at `checkpoints/resnet50-1x.pth`.
- Run `main.py` from the repository's root directory: ```bash python main.py```.
By default, training runs for 20 epochs with a validation split of 0.2.
- The script reports the test accuracy of both models and displays a bar chart comparing their classification performance.
