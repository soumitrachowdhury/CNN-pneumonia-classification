# 🩺 CNN-based Pneumonia Detection from Chest X-rays

## 📌 Project Overview

This project implements a Convolutional Neural Network (CNN) to classify chest X-ray images into two categories:

* **Pneumonia**
* **Normal**

The goal is to build a deep learning model that can automatically detect pneumonia from medical images.

---

## 📂 Dataset

The dataset is organized into three folders:

* `train/` → Training images
* `val/` → Validation images
* `test/` → Testing images

Each folder contains:

* `pneumonia/`
* `normal/`

---

## ⚙️ Methodology

### 🔹 1. Data Preprocessing

* Images resized to **224 × 224**
* Pixel values normalized (0–255 → 0–1)
* Data augmentation applied to training set:

  * Rotation
  * Zoom
  * Horizontal flip
  * Shift transformations

---

### 🔹 2. Model Architecture

A custom CNN model was built from scratch using TensorFlow/Keras:

* Conv2D (32 filters) + Batch Normalization + MaxPooling
* Conv2D (64 filters) + Batch Normalization + MaxPooling
* Conv2D (64 filters) + Batch Normalization + MaxPooling
* Flatten layer
* Dense (64 neurons, ReLU)
* Dropout (0.5)
* Output layer (Sigmoid activation)

---

### 🔹 3. Training Strategy

* Loss function: **Binary Crossentropy**
* Optimizer: **Adam**
* Callbacks used:

  * Early Stopping (to prevent overfitting)
  * Model Checkpoint (save best model)

---

### 🔹 4. Evaluation

The model was evaluated on the test dataset using accuracy and loss.

---

## 📊 Results

* **Training Accuracy:** ~95%
* **Validation Accuracy:** Fluctuating (~50%–80%)
* **Test Accuracy:** ~86%

---

## ⚠️ Observations

* The model showed signs of **overfitting**:

  * High training accuracy
  * Unstable validation performance
* Data augmentation and dropout were used to reduce overfitting.

---

## 🔧 Improvements Applied

* Reduced model complexity (128 → 64 filters)
* Added Dropout layer
* Applied stronger data augmentation
* Used Early Stopping to prevent unnecessary training

---

## 🚀 Future Improvements

* Use Transfer Learning (e.g., ResNet, MobileNet)
* Apply class balancing techniques
* Use Global Average Pooling instead of Flatten
* Improve validation stability

---

## 🛠️ Tools & Technologies

* Python
* TensorFlow / Keras
* Google Colab
* NumPy, Matplotlib

---

## 📌 Conclusion

This project demonstrates how CNNs can be applied to medical image classification.
While the model achieved reasonable accuracy, further improvements are needed to make it more robust and reliable.

---

## 👤 Author

Soumitra Chowdhury
