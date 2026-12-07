# Visual Question Answering (VQA)

## Overview

Visual Question Answering (VQA) is a multimodal deep learning task that combines Computer Vision and Natural Language Processing to answer natural language questions based on visual information.

This project explores three approaches to Visual Question Answering, ranging from conventional deep learning architectures to Transformer-based models and large Vision-Language Models (VLMs).

The primary objective is to investigate how visual and textual representations can be extracted, fused, and utilized to generate accurate answers.

## Objectives

- Develop a multimodal learning pipeline for image and text processing.
- Implement CNN-LSTM and Transformer-based VQA architectures.
- Explore feature extraction and multimodal feature fusion techniques.
- Investigate pretrained Vision-Language Models for zero-shot inference.
- Evaluate and compare different model architectures.

## Model Architectures

### 1. ResNet18 + BiLSTM

A conventional deep learning approach that combines a convolutional neural network for visual feature extraction and a bidirectional LSTM for textual feature extraction.

- **Image Encoder:** Pretrained ResNet18
- **Text Encoder:** Word Embedding and Bidirectional LSTM
- **Feature Fusion:** Concatenation
- **Classifier:** Multi-Layer Perceptron

### 2. Vision Transformer + RoBERTa

A Transformer-based architecture that leverages pretrained models to extract contextual representations from both images and natural language questions.

- **Image Encoder:** Vision Transformer (ViT)
- **Text Encoder:** RoBERTa
- **Feature Fusion:** Concatenation
- **Classifier:** Multi-Layer Perceptron

### 3. LLaVA

A large Vision-Language Model that integrates visual understanding and natural language generation.

- **Model:** LLaVA 1.5 7B
- **Approach:** Zero-shot inference
- **Framework:** Hugging Face Transformers
- **Output:** Generated answers conditioned on images and questions

## Dataset

The project uses a COCO-based Visual Question Answering dataset focused on binary Yes/No questions.

Each sample consists of:

- An image.
- A natural language question.
- A corresponding ground-truth answer.

The dataset is divided into three subsets:

| Subset     | Purpose                                    |
| ---------- | ------------------------------------------ |
| Training   | Model training                             |
| Validation | Model validation and hyperparameter tuning |
| Testing    | Final performance evaluation               |

## Author

**Duc Mai Anh**

Posts and Telecommunications Institute of Technology (PTIT)
