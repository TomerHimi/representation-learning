# Representation Learning Seminar

## Overview

A seminar project comparing image representations learned through self-supervised SimCLR pretraining with those obtained through supervised ResNet50 pretraining, using downstream image classification on the STL-10 dataset.

## Methodology

- Loading pretrained SimCLR ResNet50 and supervised ImageNet-pretrained ResNet50 encoders for comparison.
- Adding a 10-class Fully Connected classification head to each encoder.
- Fine-tuning both encoder-classifier models on labeled STL-10 training data, with a separate validation split for model selection.
- Training using the Adam optimizer and StepLR learning rate scheduler.
- Evaluating and comparing classification accuracy on the held-out test set.
