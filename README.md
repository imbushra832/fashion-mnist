# Fashion-MNIST Deep Learning Classifier

## Overview
A Deep Learning Image Classification project that builds a neural network to classify clothing and shoe items into 10 retail categories. Designed to automate e-commerce inventory classification using computer vision on the Fashion-MNIST benchmark dataset.

## Dataset
- **Source:** Fashion-MNIST
- **Size:** 60,000 training images (28×28 pixels each)
- **Sample:** 6,000-image sample included for GitHub compatibility
- **Classes:** 10 fashion categories

| Label | Category |
|-------|----------|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

## Model Architecture
```
Input Layer    → 784 neurons (28×28 flattened pixels)
Hidden Layer   → 128 neurons, ReLU activation
Dropout Layer  → 20% dropout (prevents overfitting)
Output Layer   → 10 neurons, Softmax activation
```
- **Optimizer:** Adam
- **Loss Function:** Sparse Categorical Crossentropy
- **Training:** 20 epochs with validation set monitoring

## Results
- Training and validation accuracy curves show clean convergence with no overfitting
- Model successfully classifies unseen fashion items across all 10 categories

## Tech Stack
- Python, TensorFlow/Keras, Pandas, NumPy, Scikit-learn, Matplotlib

## Files
| File | Description |
|------|-------------|
| `fashion_mnist.ipynb` | Main Jupyter notebook |
| `fashion_mnist.py` | Python script version |
| `fashion-mnist_train.csv` | Full training dataset |
| `Fashion_MNIST_Sample.csv` | 6,000-image sample dataset |
