# Deep Learning: RNN/LSTM for Sentiment Classification

## Overview

This project implements a **Deep Learning model using Recurrent Neural Networks (RNN) and Long Short-Term Memory (LSTM)** for sentiment classification.

The model is trained on the **IMDB Movie Reviews dataset** and uses an Embedding layer followed by an LSTM network to classify reviews into Positive and Negative categories.

## Objective

To build, train, and evaluate a sequence-based Deep Learning model using an LSTM architecture for sentiment classification.

## Dataset

The experiment uses the **IMDB Reviews Dataset** provided through TensorFlow/Keras.

* Training samples: 25,000
* Testing samples: 25,000
* Number of classes: 2
* Positive: 1
* Negative: 0
* Vocabulary size: 10,000
* Maximum sequence length: 200 tokens

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Scikit-learn
* Matplotlib
* Google Colab

## Deep Learning Pipeline

```text
IMDB Dataset
     ↓
Tokenization
     ↓
Sequence Padding
     ↓
Embedding Layer
     ↓
LSTM Layer
     ↓
Dense Layer
     ↓
Dropout
     ↓
Sigmoid Output
     ↓
Sentiment Prediction
     ↓
Model Evaluation
```

## Data Preprocessing

The IMDB reviews are represented as integer sequences using the most frequent 10,000 words.

All sequences are padded or truncated to a fixed length of **200 tokens** so that they can be processed by the Deep Learning model.

## Model Architecture

The Sequential Deep Learning model consists of:

* **Embedding Layer**

  * Vocabulary size: 10,000
  * Embedding dimension: 128

* **LSTM Layer**

  * Units: 64
  * Dropout: 0.2
  * Recurrent dropout: 0.2

* **Dense Layer**

  * Units: 32
  * Activation: ReLU

* **Dropout Layer**

  * Dropout rate: 0.3

* **Output Layer**

  * Units: 1
  * Activation: Sigmoid

The model contains approximately **1.33 million trainable parameters**.

## Training Configuration

| Parameter        | Value               |
| ---------------- | ------------------- |
| Optimizer        | Adam                |
| Loss Function    | Binary Crossentropy |
| Epochs           | 5                   |
| Batch Size       | 64                  |
| Validation Split | 20%                 |

## Model Evaluation

The model is evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

### Experimental Result

The test confusion matrix obtained during the experiment was:

```text
[[8235, 4265],
 [1942, 10558]]
```

The resulting test accuracy was approximately **75.17%**.

## Results

The experiment includes:

* Training vs Validation Accuracy
* Training vs Validation Loss
* Confusion Matrix
* Classification Metrics

These results are used to understand the performance of the trained LSTM model.

## Repository Structure

```text
Deep-Learning-RNN-LSTM-IMDB-Sentiment/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   └── Experiment_5_Deep_Learning_RNN_LSTM.ipynb
│
├── models/
│   └── imdb_lstm.keras
│
└── results/
    ├── accuracy_plot.png
    ├── loss_plot.png
    └── confusion_matrix.png
```

## How to Run

1. Open the notebook in Google Colab.
2. Run the cells sequentially.
3. Load the IMDB dataset using TensorFlow/Keras.
4. Preprocess and pad the review sequences.
5. Build the Embedding-LSTM model.
6. Compile and train the model.
7. Generate predictions on the test dataset.
8. Calculate classification metrics.
9. Generate the confusion matrix and performance graphs.
10. Save the trained model.

## Conclusion

A sequence-based **Deep Learning model using LSTM** was successfully implemented for sentiment classification. The experiment demonstrates the use of embeddings, recurrent neural networks, LSTM sequence modelling, model training, and performance evaluation for a real-world text classification task.
