# 😷 Face Mask Detection using CNN

## 📌 Objective

This project implements a Convolutional Neural Network (CNN) to detect whether a person is wearing a face mask or not. It classifies face images into two categories:

- ✅ with_mask  
- ❌ without_mask

---

## 📁 Dataset

- **Source:** [Kaggle - Face Mask Detection Dataset by Omkar Gurav](https://www.kaggle.com/datasets/omkargurav/face-mask-dataset)
- **Classes:**
  - `with_mask`
  - `without_mask`

### 🔧 Preprocessing
- Images resized to **100x100 pixels**
- Normalized pixel values (scaled to [0, 1])
- Labels encoded using **one-hot encoding**

---

## 🧠 Model Architecture

| Layer        | Parameters                             |
|--------------|-----------------------------------------|
| Input        | Shape = (100, 100, 3)                  |
| Conv2D       | 32 filters, 3x3 kernel, ReLU activation |
| MaxPooling2D | 2x2 pool size                           |
| Flatten      | —                                       |
| Dense        | 64 units, ReLU activation               |
| Output       | 2 units, Softmax activation             |

- **Loss Function:** Categorical Crossentropy  
- **Optimizer:** Adam

---

## 🔄 Workflow

1. Load and preprocess images
2. Convert to NumPy arrays
3. Normalize pixel values
4. One-hot encode the labels
5. Train CNN model with validation split
6. Save the model as `mask_detector.model`
7. Use OpenCV for real-time video mask detection

---

## ✅ Expected Output

- Trained CNN model with high accuracy
- Real-time face mask detection using webcam
- Face bounding boxes and label (Mask / No Mask) overlay

---



