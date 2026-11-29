# MNIST Handwritten Digit Recognition

A handwritten digit recognition project using TensorFlow and Keras. This project explores two neural network architectures — a Multilayer Perceptron (MLP) and a Convolutional Neural Network (CNN) — and compares their performance on the MNIST dataset.

## Project Overview

The objective is to classify handwritten digits (0–9) from grayscale images.

The project starts with a basic fully connected neural network as a baseline. After observing its incorrect predictions, a CNN is implemented to improve image recognition performance.

## Models Implemented

### 1. Multilayer Perceptron (MLP)

The baseline model uses fully connected layers.

- Input: 28 × 28 images flattened into 784 features
- Hidden layer: 128 neurons with ReLU activation
- Output layer: 10 neurons with Softmax activation
- Optimizer: Adam
- Loss: Sparse Categorical Crossentropy

### 2. Convolutional Neural Network (CNN)

The second model uses convolutional layers to learn spatial patterns and features from handwritten images.

Architecture:

- Conv2D: 32 filters, 3 × 3 kernel, ReLU
- MaxPooling2D: 2 × 2
- Conv2D: 64 filters, 3 × 3 kernel, ReLU
- MaxPooling2D: 2 × 2
- Flatten
- Dense: 128 neurons, ReLU
- Output: 10 neurons, Softmax

## Dataset

The project uses the MNIST handwritten digit dataset.

- Training images: 60,000
- Test images: 10,000
- Image dimensions: 28 × 28
- Image format: Grayscale
- Classes: Digits 0–9

The dataset is loaded directly through TensorFlow/Keras.

## Results and Comparison

Both models were evaluated using the same 10,000 test images.

| Metric | MLP | CNN |
|---|---:|---:|
| Test Accuracy | 97.80% | 99.13% |
| Test Loss | 0.0769 | 0.0312 |
| Incorrect Predictions | 220 | 87 |

### Observations

The CNN performed better than the baseline MLP.

- Test accuracy improved by 1.33 percentage points.
- Incorrect predictions decreased from 220 to 87.
- The CNN made approximately 60.45% fewer incorrect predictions.

This experiment demonstrates the advantage of convolutional layers for image recognition tasks, as they can learn spatial features from images rather than treating every pixel as an independent input feature.

## Evaluation

The project uses:

- Test accuracy
- Test loss
- Confusion matrix
- Incorrect prediction analysis
- Visual inspection of predictions

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
mnist-digit-recognition/
├── README.md
├── requirements.txt
├── .gitignore
├── mnist_mlp_baseline.ipynb
└── mnist_cnn.ipynb
```

## Setup and Usage

Clone the repository:

```bash
git clone https://github.com/Muhammad4241888/machine-learning-projects.git
cd machine-learning-projects/deep-learning/mnist-digit-recognition
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run either notebook to train and evaluate the corresponding model.

## Key Learning Outcomes

- Understanding fully connected neural networks.
- Understanding convolution and max-pooling operations.
- Image preprocessing and normalization.
- Training and evaluating deep-learning models.
- Comparing different neural network architectures.
- Analyzing incorrect predictions and model performance.
