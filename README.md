# Representation Learning Seminar

## Overview

A seminar project exploring self-supervised representation learning using SimCLR and comparing its learned image representations with those obtained through supervised pretraining.

The project uses the STL-10 dataset to evaluate pretrained ResNet50 encoders through a downstream image classification task.

## Methodology

- Loading pretrained SimCLR ResNet50 weights and extracting image representations using the encoder.
- Training a linear classification head on top of the extracted representations.
- Establishing a supervised baseline using a pretrained ResNet50 encoder.
- Training and validation using the labeled STL-10 dataset.
- Evaluating and comparing classification accuracy on the test set.
- Implementing the evaluation pipeline in PyTorch using Adam optimization and a learning rate scheduler.
