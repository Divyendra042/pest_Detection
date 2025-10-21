Pest Detection Using CNN
Overview

This project implements an image classification model to detect different types of pests from images. It uses Convolutional Neural Networks (CNN) with TensorFlow and Keras for accurate pest detection. The model handles multiple classes of pests and is trained with data augmentation and class balancing techniques to improve performance.

Features

Detects multiple pest types from images

Data augmentation for better generalization

Class weight balancing for imbalanced datasets

Training, validation, and testing pipeline

Confusion matrix and classification report visualization

Model checkpointing and early stopping for efficient training

Visualization of predictions on sample images

Dataset

The dataset contains images of pests categorized into different classes.

Folder structure:

pest/
  ├── class1/
  ├── class2/
  └── classN/


The dataset can be split into training, validation, and testing sets as per your choice (commonly 60% train, 20% validation, 20% test).

Requirements

Python 3.8+

TensorFlow

NumPy

Matplotlib

Seaborn

scikit-learn

Install dependencies via:

pip install -r requirements.txt

Usage

Set the path to your dataset:

dataset_dir = r"C:\path\to\pest"


Run the training script:

python train_pest_detector.py

Model Architecture

Input: Images resized to 128x128 pixels

Data Augmentation: Random flip, rotation, zoom, contrast, and translation

Convolutional Layers:

Conv2D + BatchNormalization + MaxPooling (32, 64, 128 filters)

Global Average Pooling

Dense layers: 256 neurons + Dropout

Output: Softmax activation for multi-class classification

Training

Loss: Sparse Categorical Crossentropy

Optimizer: Adam

Class weights: Automatically computed for imbalanced datasets

Epochs: 25 (with early stopping and best model checkpoint)

Validation: 10% of dataset used for validation

Callbacks:

EarlyStopping (monitor val_loss, patience=5)

ModelCheckpoint (save best model)

Evaluation

Metrics:

Accuracy

Classification report

Confusion matrix

Visualization:

Confusion matrix heatmap

Sample images with predicted and true labels

Example Outputs

Confusion matrix to check misclassifications

Sample image predictions:

True: pest_type_1
Pred: pest_type_2

File Structure
pest_detection/
├── train_pest_detector.py   # Training and evaluation script
├── best_model.h5            # Saved model after training
├── pest/                    # Dataset folder
└── requirements.txt

License

MIT License

Author
Divyendra Kantipudi
<img width="852" height="774" alt="image" src="https://github.com/user-attachments/assets/a9224059-b2e3-436c-af5b-38b73c2faa71" />

<img width="1067" height="833" alt="image" src="https://github.com/user-attachments/assets/758c60b9-fde8-455e-881e-34471e75c697" />

