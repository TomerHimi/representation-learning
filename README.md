# Representation Learning

## Overview

A comparative implementation and evaluation of self-supervised SimCLR and supervised ImageNet-pretrained ResNet50 models for image classification on the STL-10 dataset, building upon existing research and pretrained implementations.

## Methodology

- Loading pretrained SimCLR ResNet50 and supervised ImageNet-pretrained ResNet50 encoders based on existing implementations.
- Replacing the original classification layers with fully connected heads for 10-class classification.
- Fine-tuning both encoder-classifier models on labeled STL-10 training data using Adam and StepLR.
- Splitting the training data into training and validation sets for model selection.
- Evaluating and comparing classification accuracy on the held-out test set.

## Usage

Before running the script, download the pretrained SimCLR checkpoint according to the instructions in `checkpoints/instructions.md` and place it at `checkpoints/resnet50-1x.pth`.
Run `main.py` from the repository's root directory: ```bash python main.py.

The script automatically downloads the STL-10 dataset to the data directory and loads the pretrained SimCLR and supervised ImageNet-pretrained ResNet50 models.

Both models are fine-tuned using the labeled STL-10 training data, with a separate validation split for model selection. By default, training runs for 20 epochs with a validation split of 0.2.

After training, the script evaluates both models on the held-out STL-10 test set, prints their classification accuracy, and displays a bar chart comparing their performance.
