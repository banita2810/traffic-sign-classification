# Traffic Sign Classification using CNN

## Project Overview

This project implements a Deep Learning-based Traffic Sign Classification system using a Convolutional Neural Network (CNN).

The model is trained to recognize and classify traffic signs from images into 43 different classes.

## Dataset

The project uses the German Traffic Sign Recognition Benchmark (GTSRB) dataset.

The dataset contains traffic sign images belonging to 43 classes. The images are resized to 64 × 64 pixels and processed before being provided to the CNN model.

The dataset is not included in this repository because of its size.

## Technologies Used

- Python
- Jupyter Notebook
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OpenCV

## Machine Learning Approach

The project follows these major steps:

1. Dataset loading
2. Data preprocessing
3. Image resizing
4. Train-validation split
5. Label encoding
6. CNN model creation
7. Model training
8. Model validation
9. Model evaluation
10. Confusion matrix analysis

## CNN Model

A Convolutional Neural Network is used because CNNs are well suited for image classification tasks.

The model consists of convolutional layers for extracting image features, pooling layers for reducing spatial dimensions, a flattening layer, dense layers for classification, and dropout for reducing overfitting.

## Input

- Image size: 64 × 64
- Channels: 3 (RGB)
- Number of classes: 43

## Model Training

The model was trained using:

- Optimizer: Adam
- Loss function: Categorical Crossentropy
- Evaluation metric: Accuracy
- Maximum epochs: 30

Early stopping and model checkpointing were used during training to retain the best-performing model.

## Evaluation

The trained model was evaluated on the test dataset.

A confusion matrix was generated to analyze the classification performance across the different traffic sign classes.
