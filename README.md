# MNIST Digit Classification using Neural Networks (TensorFlow)

## Project Overview
- This project focuses on handwritten digit classification using the MNIST dataset.
- A Neural Network is built using TensorFlow and Keras.
- The model classifies digits from 0 to 9.
- Two architectures are implemented:
  - Neural Network with two hidden layers
  - Neural Network with one hidden layer

---

## Dataset
- **Dataset Name:** MNIST Handwritten Digits
- **Training Samples:** 60,000
- **Testing Samples:** 10,000
- **Image Size:** 28 × 28 pixels
- **Number of Classes:** 10 (digits 0–9)

---

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

---

## Model Architecture

### Model 1: Two Hidden Layers
- **Input Layer**
  - Flatten layer (28 × 28 → 784)
- **Hidden Layers**
  - Dense layer with 128 neurons and ReLU activation
  - Dense layer with 128 neurons and ReLU activation
- **Output Layer**
  - Dense layer with 10 neurons and Softmax activation

---

### Model 2: One Hidden Layer
- **Input Layer**
  - Flatten layer
- **Hidden Layer**
  - Dense layer with 128 neurons and ReLU activation
- **Output Layer**
  - Dense layer with 10 neurons and Softmax activation

---

## Data Preprocessing
- Pixel values are scaled from **[0, 255] to [0, 1]**
- This improves:
  - Faster convergence
  - Stable gradients
  - Better model performance

---

## Training Configuration
- **Optimizer:** Adam
- **Learning Rate:** 0.01
- **Loss Function:** Sparse Categorical Crossentropy
- **Metric:** Accuracy
- **Epochs:** 30

---

## Results and Observations

### Two Hidden Layers Model
- **Training Accuracy:** ~98%
- **Validation Accuracy:** ~96–97%
- **Training Loss:** Decreases steadily
- **Validation Loss:** Slightly higher than training loss

**Interpretation:**
- Model learns effectively
- Minor overfitting
- Good generalization

---

### One Hidden Layer Model
- **Training Accuracy:** ~98–99%
- **Validation Accuracy:** ~96–97%
- **Training Loss:** Very low
- **Validation Loss:** Slightly higher and fluctuating

**Interpretation:**
- Simpler model performs very well
- Minor overfitting
- Efficient and lightweight architecture

---

## Conclusion
- Neural Networks perform extremely well on MNIST.
- One hidden layer is sufficient for high accuracy.
- Additional layers add complexity with limited improvement.
- Proper normalization and optimizer choice are crucial.
