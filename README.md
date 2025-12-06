# End-to-End Deep Learning Optimization for Edge Deployment

**Name:** Raman Duggal  
**Reg No:** 12410915  
**Course:** CAB114 - Model Optimization

## 📌 Project Overview
This project tackles the challenges of deploying Deep Learning models on resource-constrained edge devices. We optimized a CNN model for the Fashion MNIST dataset to achieve high accuracy with minimal storage footprint.

## 🚀 Key Features
- **Data Pipeline:** Automated augmentation using `tf.data`.
- **Hyperparameter Tuning:** Scientifically determined network capacity (96 neurons) using Keras Tuner.
- **Regularization:** Dropout & Batch Normalization to prevent overfitting.
- **Compression:** 73.5% size reduction using TensorFlow Lite Quantization.

## 📊 Results
| Metric | Original Model | Optimized Model |
| :--- | :--- | :--- |
| **Accuracy** | ~91% | **92%** |
| **Size** | 683 KB | **181 KB** |
| **Status** | Heavy | **Edge Ready** |

## 🛠️ Tools Used
- Python, TensorFlow, Keras
- Keras Tuner
- TensorFlow Lite (TFLite)
- Matplotlib & NumPy
