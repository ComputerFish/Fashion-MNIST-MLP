# Fashion-MNIST-MLP

A beginner-friendly project for implementing Multi-Layer Perceptron (MLP) neural networks from scratch using the Fashion-MNIST dataset.

## Overview

This project is designed to help understand the fundamentals of neural networks by building an MLP from the ground up without relying on high-level frameworks. It uses the Fashion-MNIST dataset to classify clothing and fashion items.

## About Fashion-MNIST

Fashion-MNIST is a dataset of 70,000 grayscale images (28x28 pixels) across 10 fashion categories:

0. T-shirt/top
1. Trouser
2. Pullover
3. Dress
4. Coat
5. Sandal
6. Shirt
7. Sneaker
8. Bag
9. Ankle boot

The dataset is split into:
- **Training set**: 60,000 images
- **Test set**: 10,000 images

## MLP Architecture

The Multi-Layer Perceptron implemented in this project consists of:

- **Input layer**: 784 neurons (28x28 flattened image)
- **Hidden layer(s)**: Configurable number of neurons with ReLU activation
- **Output layer**: 10 neurons (one per class) with softmax activation

The notebook tests three different architectures:
- `[784, 8, 10]` - Single hidden layer with 8 neurons
- `[784, 128, 10]` - Single hidden layer with 128 neurons
- `[784, 256, 128, 10]` - Two hidden layers with 256 and 128 neurons

### Key Components

- **Forward propagation**: Computing predictions through the network
- **Backpropagation**: Computing gradients for weight updates
- **Activation function**: ReLU for hidden layers, Softmax for output layer
- **Loss function**: Cross-entropy loss for classification
- **Optimizers**: Gradient Descent (GD) and Stochastic Gradient Descent (SGD)
- **Weight initialization**: He initialization for better convergence

## Installation

```bash
# Clone the repository
git clone https://github.com/ComputerFish/Fashion-MNIST-MLP.git
cd Fashion-MNIST-MLP

# Install dependencies
pip install numpy pandas matplotlib jupyter
```

## Data Setup

The implementation uses Fashion-MNIST dataset in CSV format. You need to download the dataset:

1. Download the Fashion-MNIST CSV files:
   - `fashion-mnist_train.csv` (60,000 training samples)
   - `fashion-mnist_test.csv` (10,000 test samples)

2. Create a `data/` directory in the project root and place the CSV files there:
   ```bash
   mkdir -p data
   # Place fashion-mnist_train.csv and fashion-mnist_test.csv in the data/ directory
   ```

You can download the Fashion-MNIST CSV files from [Kaggle](https://www.kaggle.com/datasets/zalando-research/fashionmnist) or the [official repository](https://github.com/zalandoresearch/fashion-mnist).

## Usage

Run the Jupyter notebook `MNIST-MLP-Github.ipynb` to train and evaluate the MLP models:

```bash
jupyter notebook MNIST-MLP-Github.ipynb
```

The notebook includes:

1. **Data Loading**: Loads Fashion-MNIST from CSV files with NumPy
2. **Exploratory Data Analysis**: Visualizes sample images from the dataset
3. **MLP Implementation**: Complete from-scratch implementation of:
   - Softmax and ReLU activation functions
   - Cross-entropy loss
   - Forward and backward propagation
   - MLP class with configurable architecture
4. **Training**: Two optimization methods:
   - Gradient Descent (GD) - uses full batch
   - Stochastic Gradient Descent (SGD) - uses mini-batches
5. **Hyperparameter Grid Search**: Tests combinations of:
   - Architectures: `[784, 8, 10]`, `[784, 128, 10]`, `[784, 256, 128, 10]`
   - Methods: GD, SGD
   - Learning rates: 0.1, 0.05
   - Epochs: 5, 12, 20
6. **Evaluation**: Validation and test accuracy, with training curves
7. **Results**: Summary table and visualization plots

## Learning Objectives

This project helps understand:

- How neural networks process data through forward propagation
- How backpropagation computes gradients for learning
- The impact of hyperparameters (learning rate, architecture, batch size, epochs)
- The role of ReLU activation in non-linear transformations
- The difference between Gradient Descent (GD) and Stochastic Gradient Descent (SGD)
- How to implement neural network components from scratch using NumPy
- Importance of proper weight initialization (He initialization)
- How to evaluate and compare different model configurations
- Practical aspects of training and validating neural networks

## Project Structure

```
Fashion-MNIST-MLP/
├── README.md                    # Project documentation
├── MNIST-MLP-Github.ipynb       # Jupyter notebook with complete implementation
└── data/                        # Directory for Fashion-MNIST CSV files
    ├── fashion-mnist_train.csv  # Training data (60,000 samples)
    └── fashion-mnist_test.csv   # Test data (10,000 samples)
```

## Future Improvements

- Add momentum or Adam optimizer
- Implement additional activation functions (sigmoid, tanh, Leaky ReLU)
- Add dropout for regularization
- Implement batch normalization
- Add learning rate scheduling
- Implement early stopping
- Visualize decision boundaries
- Compare with other architectures (CNN)
- Add support for loading data directly from Keras/TensorFlow datasets

## Resources

- [Fashion-MNIST Dataset](https://github.com/zalandoresearch/fashion-mnist)
- [Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/)
- [3Blue1Brown Neural Networks Series](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)

## License

This is a personal learning project. Feel free to use and modify the code for educational purposes.

## Acknowledgments

- Fashion-MNIST dataset by Zalando Research
- Inspired by various online tutorials and courses on neural networks
