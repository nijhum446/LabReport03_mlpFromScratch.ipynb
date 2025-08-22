# LabReport03 - MLP from Scratch (XOR Task)

This project implements a **2-2-1 Multi-Layer Perceptron (MLP)** from scratch in NumPy to solve the XOR classification problem. Training is done using manual backpropagation with Mean Squared Error loss and custom weight updates.

---

## Model
- **Architecture:** 2 input neurons → 2 hidden neurons → 1 output neuron  
- **Hidden activations:** Sigmoid / ReLU (tested)  
- **Output activation:** Sigmoid  
- **Loss function:** Mean Squared Error (MSE)  
- **Optimizer:** Manual gradient descent

---

## Hyperparameters Tested
- Learning rates: {0.01, 0.1, 0.5}  
- Iterations: {500, 1000, 5000}  
- Hidden activations: Sigmoid, ReLU

---

## Custom Evaluation Metrics
- Accuracy  
- Confusion Matrix  
- Precision, Recall, F1-score  
- ROC curve (from scratch)

---

## How to Run
1. Open `LabReport03_mlpFromScratch.ipynb` in Google Colab.  
2. Run all cells in order.  
3. The notebook will:
   - Train the MLP with different hyperparameters
   - Select the best learning rate, iterations, and activation
   - Display evaluation metrics and plots

---

## Results
*(Replace with actual numbers from your run)*

- **Best hyperparameters:** lr = X, iterations = Y, activation = Z  
- **Accuracy:** X.XX  
- **Precision / Recall / F1:** X.XX / X.XX / X.XX  
- **ROC curve and loss curve shown in notebook**

---

## Files
- `LabReport03_mlpFromScratch.ipynb` → Colab notebook with all code  
- `README.md` → This file summarizing the project

---
