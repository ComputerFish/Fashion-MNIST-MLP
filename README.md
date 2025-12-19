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
- **Hidden layer(s)**: Configurable number of neurons with activation functions
- **Output layer**: 10 neurons (one per class) with softmax activation

### Key Components

- **Forward propagation**: Computing predictions through the network
- **Backpropagation**: Computing gradients for weight updates
- **Activation functions**: ReLU, sigmoid, or tanh for hidden layers
- **Loss function**: Cross-entropy loss for classification
- **Optimizer**: Stochastic Gradient Descent (SGD) or variants

## Installation

```bash
# Clone the repository
git clone https://github.com/ComputerFish/Fashion-MNIST-MLP.git
cd Fashion-MNIST-MLP

# Install dependencies
pip install numpy matplotlib tensorflow  # TensorFlow includes Keras for loading Fashion-MNIST
```

## Usage

```python
# Load and preprocess the Fashion-MNIST dataset
# Initialize the MLP with desired architecture
# Train the model
# Evaluate on test set
# Visualize results
```

## Learning Objectives

This project helps understand:

- How neural networks process data through forward propagation
- How backpropagation computes gradients for learning
- The impact of hyperparameters (learning rate, batch size, epochs)
- The role of activation functions in non-linear transformations
- How to implement gradient descent optimization from scratch
- Practical aspects of training neural networks

## Project Structure

```
Fashion-MNIST-MLP/
├── README.md           # Project documentation
└── (code files to be added)
```

## Future Improvements

- Add momentum or Adam optimizer
- Implement dropout for regularization
- Add batch normalization
- Visualize decision boundaries
- Compare with other architectures (CNN)
- Add learning rate scheduling
- Implement early stopping

## Resources

- [Fashion-MNIST Dataset](https://github.com/zalandoresearch/fashion-mnist)
- [Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/)
- [3Blue1Brown Neural Networks Series](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)

## License

This is a personal learning project. Feel free to use and modify the code for educational purposes.

## Acknowledgments

- Fashion-MNIST dataset by Zalando Research
- Inspired by various online tutorials and courses on neural networks
