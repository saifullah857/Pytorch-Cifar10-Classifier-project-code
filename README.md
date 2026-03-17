
# CIFAR-10 Convolutional Neural Network (CNN) 🧠👁️

![Python](https://img.shields.io/badge/Python-3.10-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)
![Accuracy](https://img.shields.io/badge/Accuracy-~74%25-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)

A custom PyTorch-based Convolutional Neural Network (CNN) built to classify images from the CIFAR-10 dataset. This project demonstrates end-to-end deep learning workflow, including data loading, image normalization, custom architecture design, and a complete training/validation loop.

## 📊 Dataset Overview

This model is trained on the **CIFAR-10** dataset, which consists of 60,000 32x32 color images in 10 different classes, with 6,000 images per class. 

The 10 classes are:
`Airplane` | `Automobile` | `Bird` | `Cat` | `Deer` | `Dog` | `Frog` | `Horse` | `Ship` | `Truck`

*Images are transformed to PyTorch Tensors and normalized to a range of `[-1, 1]` using a mean and standard deviation of `0.5` across all three RGB channels.*

## 🏗️ Model Architecture

The custom CNN architecture consists of three convolutional blocks followed by two fully connected (dense) layers. 

| Layer | Type | Configuration | Activation / Pooling |
| :--- | :--- | :--- | :--- |
| **1** | Conv2D | In: 3, Out: 32, Kernel: 3x3, Padding: 1 | ReLU + MaxPool (2x2) |
| **2** | Conv2D | In: 32, Out: 64, Kernel: 3x3, Padding: 1 | ReLU + MaxPool (2x2) |
| **3** | Conv2D | In: 64, Out: 128, Kernel: 3x3, Padding: 1| ReLU + MaxPool (2x2) |
| **4** | Flatten | Reshapes `128 x 4 x 4` tensor | - |
| **5** | Linear (FC) | In: 2048, Out: 256 | ReLU |
| **6** | Linear (FC) | In: 256, Out: 10 (Classes) | - |

## ⚙️ Hyperparameters

* **Loss Function:** Cross-Entropy Loss (`nn.CrossEntropyLoss`)
* **Optimizer:** Adam (`optim.Adam`)
* **Batch Size:** 64
* **Epochs:** 10

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/your-repo-name.git](https://github.com/yourusername/your-repo-name.git)
   cd your-repo-name
   ```

2. **Install the required dependencies:**
   Ensure you have Python 3.8+ installed, then run:
   ```bash
   pip install torch torchvision jupyterlab
   ```

3. **Run the Notebook:**
   Launch Jupyter Notebook or JupyterLab to execute the code.
   ```bash
   jupyter notebook CNN_for_CIFAR10.ipynb
   ```

## 📈 Results & Performance

After 10 epochs of training, the model achieves the following performance on the validation set:

* **Training Loss:** ~0.068
* **Validation Accuracy:** **~74.00%**

*(Note: The training logs indicate that the model begins to memorize the training data around Epoch 4, as training loss approaches 0 while validation loss increases. Future iterations could implement Data Augmentation, Dropout layers, or Weight Decay to mitigate this variance.)*

## 👨‍💻 Author

**Saif Ullah** *AI/ML Engineer*
```

