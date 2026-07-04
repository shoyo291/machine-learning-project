# IMDB Sentiment Analysis using Deep Learning

## Project Overview

This project implements a basic feedforward neural network using TensorFlow to perform binary sentiment classification on the IMDB Movie Reviews dataset. The model predicts whether a movie review is **positive** or **negative**.

---

## Dataset

- **Dataset:** IMDB Movie Reviews
- **Framework:** TensorFlow / Keras
- **Task:** Binary Sentiment Classification
- **Vocabulary Size:** 10,000 most frequent words

---

## Data Preprocessing

The following preprocessing steps were performed:

- Loaded the IMDB dataset using TensorFlow.
- Converted integer sequences into Multi-Hot encoded vectors.
- Converted labels to `float32`.
- Split the training data into training and validation sets (80% / 20%).
- Prepared the data for neural network training.

---

## Model Architecture

The neural network consists of:

- Input Layer (10,000 features)
- Dense Layer (16 neurons, ReLU)
- Dropout (0.3)
- Dense Layer (16 neurons, ReLU)
- Dropout (0.3)
- Output Layer (1 neuron, Sigmoid)

Optimizer:
- Adam (Learning Rate = 0.001)

Loss Function:
- Binary Crossentropy

Evaluation Metric:
- Accuracy

---

## Training

The model was trained using:

- Batch Size: 512
- Maximum Epochs: 20

Training optimization techniques:

- EarlyStopping
- ReduceLROnPlateau

These callbacks help reduce overfitting and improve convergence.

---

## Model Evaluation

The trained model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

---

## Performance Analysis

The neural network achieved good performance on the IMDB sentiment classification task. Training and validation accuracy improved consistently while the validation loss decreased, indicating effective learning.

EarlyStopping prevented unnecessary training by restoring the best-performing model weights. ReduceLROnPlateau automatically reduced the learning rate when validation performance stopped improving, allowing the optimizer to converge more effectively.

The evaluation metrics showed balanced performance between positive and negative reviews, demonstrating that the model generalizes well to unseen data.

---

## Possible Improvements

Future improvements include:

- Increasing the number of hidden neurons.
- Experimenting with deeper neural networks.
- Hyperparameter tuning.
- Using Embedding layers instead of Multi-Hot Encoding.
- Implementing LSTM or GRU networks.
- Using Transformer-based models such as BERT for improved language understanding.

---

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## Results

The model successfully classifies movie reviews into positive and negative sentiments using a simple feedforward neural network and demonstrates the effectiveness of deep learning for text classification.
