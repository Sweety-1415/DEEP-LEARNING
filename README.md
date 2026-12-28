# 🧠 Deep Learning – Notes & Implementations from Scratch

Welcome to my **Deep Learning Learning Repository!**

This repository contains my Deep Learning notes, mathematical explanations, neural network architectures, and practical implementations.

My main objective is to understand how Deep Learning models work internally by studying their mathematical foundations, understanding the training process, and implementing neural network architectures to solve real-world problems.

I focus on understanding the mathematics behind forward propagation, loss calculation, backpropagation, gradient descent, and how neural networks learn complex patterns from data.

---

## 📌 What is Deep Learning?

**Deep Learning (DL)** is a subfield of Machine Learning that uses artificial neural networks with multiple layers to learn complex patterns and representations from large amounts of data.

It is inspired by the structure and functioning of the human brain, where interconnected neurons process information and learn patterns.

Unlike traditional Machine Learning, Deep Learning automatically learns important features from raw data through multiple layers of neural networks.

**Examples:**
- Image classification
- Face recognition
- Speech recognition
- Natural Language Processing (NLP)
- Object detection
- Text generation
- Image generation

---

## ⚙️ How Does Deep Learning Work?

Deep Learning models learn patterns through multiple interconnected layers.

1. **Input Layer:** Receives input data such as images, text, or numerical values.
2. **Hidden Layers:** Extracts patterns and learns complex representations.
3. **Forward Propagation:** Passes input data through the network to generate predictions.
4. **Loss Calculation:** Measures the difference between actual and predicted outputs.
5. **Backpropagation:** Calculates gradients to understand how model parameters contribute to the error.
6. **Optimizer:** Updates weights and biases to minimize the loss.
7. **Training:** Repeats the process over multiple epochs until the model learns useful patterns.

---

## 📚 Neural Network Architectures

Deep Learning contains different neural network architectures designed for different types of data and problems.

### 1. Convolutional Neural Networks (CNN)

**Definition:**

A Convolutional Neural Network (CNN) is a type of deep learning architecture mainly designed to process grid-like data, especially images.

CNN automatically extracts important features such as edges, textures, shapes, and objects using convolutional filters.

**Main Components:**

- Convolution Layer
- Activation Function (ReLU)
- Pooling Layer
- Flatten Layer
- Fully Connected Layer
- Output Layer

**How CNN Works:**

1. Takes an image as input.
2. Applies convolution filters to extract features.
3. Uses activation functions to introduce non-linearity.
4. Applies pooling to reduce spatial dimensions.
5. Flattens extracted features.
6. Passes features through fully connected layers.
7. Predicts the final class.

**Projects Implemented:**

| Project | Description |
|---|---|
| Digit Prediction | Classifies handwritten digits into categories from 0 to 9 using CNN. |
| Cat and Dog Classification | Classifies images into two categories: Cat and Dog using CNN. |

**Applications:**
- Face recognition
- Medical image classification
- Object detection
- Image recognition
- Autonomous vehicles

---

### 2. Recurrent Neural Networks (RNN)

**Definition:**

A Recurrent Neural Network (RNN) is a neural network architecture designed to process sequential data by maintaining information from previous time steps through a hidden state.

Unlike traditional feedforward neural networks, RNNs use recurrent connections to maintain information about previous inputs.

**Applications:**
- Text processing
- Speech recognition
- Time-series forecasting
- Language modeling
- Sequence prediction

#### A. One-to-One RNN

A One-to-One architecture takes one input and produces one output.

It represents a basic neural network structure rather than a sequence-processing RNN architecture.

**Example:** Image classification.

#### B. Vanilla RNN

**Definition:**

Vanilla RNN is the basic recurrent neural network architecture that processes sequential data using a hidden state updated at every time step.

It uses the previous hidden state and current input to calculate the next hidden state.

**Main Components:**
- Input
- Hidden State
- Recurrent Connection
- Activation Function (Tanh)
- Output Layer

**Mathematical Concepts:**
- Hidden state calculation
- Weight matrices
- Bias terms
- Activation functions
- Forward propagation through time
- Backpropagation Through Time (BPTT)
- Vanishing and exploding gradients

**Applications:**
- Text prediction
- Sequence classification
- Time-series prediction

---

### 3. Long Short-Term Memory (LSTM)

**Definition:**

Long Short-Term Memory (LSTM) is an advanced type of Recurrent Neural Network designed to learn long-term dependencies in sequential data.

It solves the vanishing gradient problem of traditional RNNs more effectively through a memory cell and gating mechanisms.

**Main Components:**

1. Forget Gate – Decides what information should be removed from the cell state.
2. Input Gate – Decides what new information should be stored.
3. Cell State – Maintains long-term information.
4. Output Gate – Determines what information should be passed to the next hidden state.

**Mathematical Concepts:**
- Sigmoid activation function
- Tanh activation function
- Forget gate calculation
- Input gate calculation
- Cell state update
- Output gate calculation
- Backpropagation Through Time

**Applications:**
- Speech recognition
- Language modeling
- Time-series forecasting
- Sentiment analysis
- Text generation

---

### 4. Gated Recurrent Unit (GRU)

**Definition:**

Gated Recurrent Unit (GRU) is a type of Recurrent Neural Network that uses gating mechanisms to control the flow of information through sequential data.

It is a simplified alternative to LSTM that combines the cell state and hidden state into a single hidden state.

**Main Components:**

1. Update Gate – Controls how much previous information should be retained.
2. Reset Gate – Controls how much previous information should be forgotten when calculating new information.
3. Hidden State – Stores the information passed across time steps.

**Mathematical Concepts:**
- Update gate calculation
- Reset gate calculation
- Candidate hidden state
- Hidden state update
- Sigmoid and Tanh activation functions
- Backpropagation Through Time

**Applications:**
- Text classification
- Speech recognition
- Language modeling
- Time-series prediction

---

### 5. Transformer Architecture

**Definition:**

The Transformer is a deep learning architecture introduced in the research paper *Attention Is All You Need (2017)*.

It uses an attention mechanism to understand relationships between different elements in a sequence without relying on recurrent connections.

Unlike RNN-based architectures, Transformers can process sequence positions in parallel during training.

**Main Components:**

1. Input Embedding – Converts tokens into numerical vector representations.
2. Positional Encoding – Provides information about token positions.
3. Self-Attention – Identifies relationships between different tokens.
4. Multi-Head Attention – Learns different relationships using multiple attention heads.
5. Feed Forward Network – Applies nonlinear transformations to token representations.
6. Residual Connections – Help information and gradients flow through deeper networks.
7. Layer Normalization – Normalizes intermediate representations.
8. Encoder and Decoder – Process input sequences and generate output sequences in the original encoder-decoder architecture.

**Mathematical Concepts:**

- Token embeddings
- Positional encoding
- Query, Key, and Value matrices
- Scaled Dot-Product Attention
- Softmax function
- Multi-Head Attention
- Feed Forward Network
- Residual connections
- Layer Normalization
- Cross-Attention
- Masked Self-Attention

**Applications:**
- Large Language Models (LLMs)
- Machine translation
- Text summarization
- Question answering
- Text generation
- Computer vision
- Multimodal AI

---

## 🧮 Mathematical Foundations Covered

Understanding mathematics is essential for understanding how Deep Learning models learn.

The mathematical concepts covered in this repository include:

| Mathematical Concept | Purpose |
|---|---|
| Linear Algebra | Matrix operations, vectors, and weight calculations. |
| Differentiation | Calculates derivatives of functions. |
| Chain Rule | Essential for backpropagation. |
| Partial Derivatives | Calculates gradients with respect to individual parameters. |
| Probability | Helps understand prediction uncertainty and distributions. |
| Statistics | Helps understand data distributions and patterns. |
| Loss Functions | Measures prediction errors. |
| Gradient Descent | Updates model parameters to minimize loss. |
| Optimization | Improves the model's learning process. |
| Activation Functions | Introduces non-linearity into neural networks. |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Mathematical and numerical operations |
| Matplotlib | Visualization |
| Pandas | Dataset handling |
| TensorFlow / Keras or PyTorch | Neural network implementation and training |
| Jupyter Notebook | Coding practice and experimentation |
| Google Colab | Model training and GPU-based experiments |

---

## 🎯 Learning Objectives

- Understand Deep Learning from fundamentals to advanced architectures.
- Understand how artificial neural networks learn patterns.
- Develop strong mathematical foundations for neural networks.
- Understand forward propagation and backpropagation.
- Implement CNN architectures for image classification.
- Understand sequential learning using RNN, LSTM, and GRU.
- Understand attention mechanisms and Transformer architectures.
- Learn how weights and biases are updated during training.
- Build practical Deep Learning projects.
- Develop a strong foundation for Generative AI and Large Language Models.

---
