# Handwritten Digit Recognition (Mini MNIST Classifier)

##  Overview
This project is a **Handwritten Digit Recognition System** that uses a **Convolutional Neural Network (CNN)** trained on the **MNIST dataset** to classify digits (0–9) drawn on paper and captured through a **webcam**.

It combines **Deep Learning** and **Computer Vision (OpenCV)** to detect, preprocess, and predict digits in real-world scenarios.

---

##  Features
- Train a CNN model on MNIST dataset  
- Save and load the trained model (`digit_model.h5`)  
- Capture handwritten digits using a webcam  
- Preprocess captured image using OpenCV:
  - Grayscale conversion  
  - Adaptive thresholding  
  - Contour detection & cropping  
  - Resizing to MNIST format (28×28)  
- Predict the digit using the trained CNN model  

---

##  Tech Stack
- **Python 3.10+**
- **TensorFlow / Keras** – Model training and prediction  
- **OpenCV** – Image capture and preprocessing  
- **NumPy** – Array and image data handling  
- **Matplotlib** – Visualization  

---

##  Steps to Run

1. **Install dependencies**
   ```bash
   pip install tensorflow opencv-python numpy matplotlib imutils
   ```

2. **Train the CNN**
   ```python
   # train_model.py
   # (Loads MNIST, builds CNN, trains, saves model)
   model.save("digit_model.h5")
   ```

3. **Capture a handwritten digit**
   ```python
   # capture_digit.py
   # (Press SPACE to capture, ESC to exit)
   ```

4. **Preprocess and predict**
   ```python
   # preprocess_and_predict.py
   # (Prepares the image and uses CNN for prediction)
   ```

5. **Output**
   ```
   Predicted Digit: 5
   ```

---

##  Model Summary
| Layer | Output Shape | Parameters |
|--------|----------------|-------------|
| Conv2D + MaxPooling | (13, 13, 32) | 320 |
| Conv2D + MaxPooling | (5, 5, 64) | 18,496 |
| Dense + Output | (64 → 10) | 103,000+ |
| **Total Parameters** | **~122K** |

Accuracy: **~99.3% on MNIST test set**

---

##  File Structure
```
handwritten_digit_recognition/
│
├── train_model.py
├── capture_digit.py
├── preprocess_and_predict.py
├── digit_model.h5
└── README.md
```

---

##  Next Steps (Optional Upgrades)
-  **Real-time prediction** from webcam feed  
-  **Digit drawing GUI** (draw directly on screen)  
-  Convert into a **mobile app** (using TensorFlow Lite)  
-  Deploy with a small **FastAPI/Flask** backend + frontend  
