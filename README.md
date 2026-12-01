# RBIF 125 – Homework 5: Deep Learning with CNNs


This homework makes a simple Convolutional Neural Network (CNN) built with PyTorch to classify chest X-ray images as either Normal or Pneumonia-positive using the PneumoniaMNIST dataset.

## Procedure 

- Dataset: PneumoniaMNIST (MedMNIST)
- Model: Custom CNN with three convolutional layers, ReLU activation, max pooling, and dropout.
- Preprocessing: Images converted to tensors and normalized.
- Training: Adam optimizer with Cross-Entropy Loss.
- Evaluation: Training and validation loss/accuracy, test accuracy, precision, recall, F1-score, and confusion matrix.

The dataset was divided into training, validation, and testing sets. The model was trained using batches of 128 images, and the best-performing model was saved based on validation accuracy.


## Results

Model performance was evaluated on the held-out test dataset using standard classification metrics. Training and validation curves, a confusion matrix, and sample predictions were also generated to visualize model performance.

The model showed moderate performance, with room for improvement in its training behavior and classification accuracy.





References:

PyTorch Documentation

Yang et al. (2023). MedMNIST v2: A large-scale lightweight benchmark for 2D and 3D biomedical image classification. Scientific Data.
