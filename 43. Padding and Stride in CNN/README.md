# Padding and Stride in CNN

## 📑 Table of Contents

1. [Introduction](#1-introduction)
2. [Padding in CNN](#2-padding-in-cnn)
3. [Stride in CNN](#3-stride-in-cnn)
4. [Difference Between Padding and Stride](#4-difference-between-padding-and-stride)
5. [Output Size Formula](#5-output-size-formula)
6. [Padding vs Stride: Key Takeaways](#6-padding-vs-stride-key-takeaways)
7. [Conclusion](#7-conclusion)

---

## 1. Introduction

In a Convolutional Neural Network (CNN), **Padding and Stride** are two important parameters used during the convolution operation.

They control how a filter (kernel) moves over an input image and determine the size of the resulting feature map.

---

## 2. Padding in CNN

### What is Padding?

Padding is the process of adding extra pixels (usually zeros) around the boundaries of an input image before applying the convolution operation.

It helps preserve the spatial dimensions of the input image and prevents the loss of information from its edges.

### Why is Padding Required?

1. **Preserves Dimensions:** Helps maintain the height and width of the input image.
2. **Prevents Information Loss:** Allows the filter to process pixels near the image boundaries.
3. **Controls Output Size:** Helps control the dimensions of the resulting feature map.
4. **Improves Feature Extraction:** Ensures that edge information can contribute to feature extraction.

### Types of Padding

#### A. Valid Padding

- No padding is added to the input image.
- The filter operates only where it completely fits inside the input.
- The output feature map becomes smaller than the input.

#### B. Same Padding

- Padding is added around the input image.
- Generally, it maintains the same output height and width as the input when stride = 1.
- Helps preserve spatial information.

### Example of Padding

Suppose we have a 3 × 3 input image:

```text
1  2  3
4  5  6
7  8  9
```

After applying zero padding of 1:

```text
0  0  0  0  0
0  1  2  3  0
0  4  5  6  0
0  7  8  9  0
0  0  0  0  0
```

The input size changes from 3 × 3 to 5 × 5.

---

## 3. Stride in CNN

### What is Stride?

Stride defines the number of pixels by which a convolutional filter (kernel) moves across the input image during the convolution operation.

In simple words, it determines how many steps the filter takes each time it moves horizontally or vertically.

### Why are Strides Required?

1. **Reduces Feature Map Size:** Helps decrease the spatial dimensions of the output.
2. **Reduces Computation:** Smaller feature maps require fewer calculations in subsequent layers.
3. **Controls Filter Movement:** Determines how frequently the filter processes different regions of the image.
4. **Controls Spatial Information:** Larger strides may skip some spatial details, while smaller strides preserve more information.

### Types of Stride

#### A. Stride = 1

- The filter moves one pixel at a time.
- Produces a relatively larger feature map.
- Preserves more spatial information.

#### B. Stride = 2

- The filter moves two pixels at a time.
- Produces a smaller feature map.
- Reduces computational requirements but may lose some fine details.

---

## 4. Difference Between Padding and Stride

| Padding | Stride |
|---|---|
| Adds extra pixels around the input. | Controls how many pixels the filter moves. |
| Helps preserve edge information. | Controls the spatial size of the output. |
| Can increase the effective input dimensions. | Larger stride generally reduces output dimensions. |
| Common types are Valid and Same. | Common values are 1, 2, etc. |

---

## 5. Output Size Formula

The output feature map dimensions can be calculated using:

```math
Output = \left\lfloor \frac{i-k+2p}{s} \right\rfloor + 1
```

Where:

- **i** = Input image dimension
- **k** = Filter (kernel) dimension
- **p** = Padding
- **s** = Stride
- **Output** = Output feature map dimension

The formula is applied separately to height and width.

### Example

Given:

- Input image = 5 × 5
- Filter size = 3 × 3
- Padding = 0
- Stride = 1

Using the formula:

```math
Output = \frac{5-3+2(0)}{1}+1
```

```math
Output = 3
```

Therefore, the output feature map size is **3 × 3**.

### Effect of Different Strides

Given an input of 5 × 5, filter of 3 × 3, and padding of 0:

| Stride | Output Feature Map |
|---|---|
| 1 | 3 × 3 |
| 2 | 2 × 2 |

---

## 6. Padding vs Stride: Key Takeaways

- Padding is used to add extra pixels around an input image.
- Stride determines the movement of the convolutional filter.
- Padding helps preserve spatial dimensions and edge information.
- Stride helps control output dimensions and computational cost.
- Both parameters play an important role in controlling the feature map size in CNNs.

---

## 7. Conclusion

Padding and Stride are essential parameters in CNN architecture.

Padding helps preserve information near image boundaries, whereas Stride controls the movement of the filter across the image.

Together, they determine the spatial dimensions of feature maps and influence the efficiency of convolutional neural networks.
