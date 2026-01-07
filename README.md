# Handwritten Equation Solver

A Computer Vision system that detects, segments, and solves handwritten mathematical expressions.

## 🚀 Key Features
* **Digit & Symbol Recognition:** Custom Convolutional Neural Network (CNN) trained on the MNIST dataset to recognize digits (0-9) and operators (+, -, *, /).
* **Image Processing Pipeline:** Uses OpenCV for adaptive thresholding, contour detection, and character segmentation.

## 🛠️ Tech Stack
* **Language:** Python
* **Computer Vision:** OpenCV (`cv2`)
* **Deep Learning:** TensorFlow / Keras
* **Math Logic:** NumPy

## 📂 Project Structure
* `Equation_solver.ipynb`: The script used to build and train the CNN model on the dataset.
* `Final_Equation_Solver.py`: The main application that loads the trained model, processes the input image, and outputs the solution.

