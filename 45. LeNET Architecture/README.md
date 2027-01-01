# LeNet-5 Convolutional Neural Network

## 📌 Introduction

**LeNet-5** is one of the earliest successful Convolutional Neural Networks. It was presented by **Yann LeCun, Léon Bottou, Yoshua Bengio and Patrick Haffner** in the 1998 paper *Gradient-Based Learning Applied to Document Recognition*.

It was designed for handwritten character recognition, such as reading digits on bank cheques.

---

## 🏗️ Architecture

![LeNet-5 architecture diagram](lenet5.svg)

```text
Input (32×32×1)
  → C1: Conv → S2: Pool
  → C3: Conv → S4: Pool
  → C5: Conv → F6: Dense → Output (10)
```

| Layer | Type | Filters / Units | Kernel / Stride | Output Shape | Parameters |
|---|---|---|---|---|---|
| Input | Image | - | - | 32×32×1 | 0 |
| C1 | Convolution | 6 | 5×5 / 1 | 28×28×6 | 156 |
| S2 | Average Pooling | - | 2×2 / 2 | 14×14×6 | 0 |
| C3 | Convolution | 16 | 5×5 / 1 | 10×10×16 | 2,416 |
| S4 | Average Pooling | - | 2×2 / 2 | 5×5×16 | 0 |
| C5 | Convolution | 120 | 5×5 / 1 | 1×1×120 | 48,120 |
| F6 | Fully Connected | 84 | - | 84 | 10,164 |
| Output | Fully Connected | 10 | - | 10 | 850 |

**Total trainable parameters (modern version): 61,706**

### Original vs Modern Implementation

| Feature | Original (1998) | Modern version used here |
|---|---|---|
| Pooling | Subsampling with trainable weight and bias | Average pooling |
| C3 connections | Partially connected to S2 | Fully connected to S2 |
| Output layer | Radial Basis Function (RBF) units | Softmax |
| Activation | Scaled tanh | tanh |

---

## 💻 Implementation (TensorFlow / Keras)

MNIST images are 28×28. Using `padding="same"` in C1 keeps the output at 28×28, matching LeNet-5 with a 32×32 input.

```python
from tensorflow import keras
from tensorflow.keras import layers
from tensorflow.keras.datasets import mnist

# Load and preprocess data
(X_train, y_train), (X_test, y_test) = mnist.load_data()
X_train = X_train.reshape(-1, 28, 28, 1).astype("float32") / 255.0
X_test = X_test.reshape(-1, 28, 28, 1).astype("float32") / 255.0

# Build LeNet-5
model = keras.Sequential([
    keras.Input(shape=(28, 28, 1)),

    layers.Conv2D(6, kernel_size=5, padding="same", activation="tanh"),   # C1
    layers.AveragePooling2D(pool_size=2, strides=2),                      # S2

    layers.Conv2D(16, kernel_size=5, padding="valid", activation="tanh"), # C3
    layers.AveragePooling2D(pool_size=2, strides=2),                      # S4

    layers.Conv2D(120, kernel_size=5, activation="tanh"),                 # C5
    layers.Flatten(),

    layers.Dense(84, activation="tanh"),                                  # F6
    layers.Dense(10, activation="softmax"),                               # Output
])

model.summary()

model.compile(
    optimizer="adam",
    loss="sparse_categorical_crossentropy",
    metrics=["accuracy"],
)

model.fit(X_train, y_train, batch_size=128, epochs=10, validation_split=0.1)

test_loss, test_acc = model.evaluate(X_test, y_test)
print(f"Test accuracy: {test_acc:.4f}")
```

---



## ✅ Advantages

- Small and fast to train, even on a CPU.
- Learns features directly from pixels.
- Uses weight sharing, which reduces the number of parameters.

## ⚠️ Limitations

- Too shallow for complex, high-resolution images.
- `tanh` can suffer from vanishing gradients.
- The original design has no dropout or batch normalization.

---

## 🌍 Applications

- Handwritten digit recognition
- Bank cheque processing
- Postal code reading
- Learning the basics of CNNs

---

## 📚 Reference

Y. LeCun, L. Bottou, Y. Bengio and P. Haffner, "Gradient-Based Learning Applied to Document Recognition," *Proceedings of the IEEE*, 86(11), 2278–2324, 1998.
