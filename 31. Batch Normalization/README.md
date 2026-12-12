
# Batch Normalization in Deep Learning

## 1. What is Internal Covariate Shift?

**Internal Covariate Shift** refers to the change in the distribution of inputs to the hidden layers of a neural network during training due to updates in the weights and biases of previous layers.

### Why does it happen?

Consider a neural network with three hidden layers:

1. Layer 1 produces outputs based on its weights and biases.
2. During backpropagation, the weights of Layer 1 are updated.
3. Due to these updates, the output distribution of Layer 1 may change.
4. Layer 2 receives inputs with a different distribution.
5. Layer 2 needs to adapt to these changing inputs during training.

This phenomenon was called **Internal Covariate Shift**.

---

## 2. What is Batch Normalization?

**Batch Normalization (Batch Norm)** is a technique used in deep neural networks to normalize the activations of a layer using the mean and variance of a mini-batch.

It helps make the training process more stable and can allow the use of higher learning rates.

Batch Normalization was introduced by Sergey Ioffe and Christian Szegedy in 2015.

---

## 3. Why Do We Use Batch Normalization?

During neural network training:

- The weights of previous layers keep changing.
- The activations passed to subsequent layers may have changing distributions.
- This can make optimization difficult and sensitive to initialization and learning rates.

Batch Normalization helps by normalizing the activations, making optimization more stable.

**Main purpose:**
- Stabilize the training process.
- Improve gradient flow.
- Allow higher learning rates.
- Reduce sensitivity to weight initialization.

---

## 4. How Does Batch Normalization Work?

Batch Normalization performs the following operations:

### Step 1: Calculate Mini-Batch Mean

For a mini-batch containing `m` samples:

\[
\mu_B = \frac{1}{m}\sum_{i=1}^{m}x_i
\]

### Step 2: Calculate Mini-Batch Variance

\[
\sigma_B^2 = \frac{1}{m}\sum_{i=1}^{m}(x_i-\mu_B)^2
\]

### Step 3: Normalize the Inputs

\[
\hat{x}_i = \frac{x_i-\mu_B}{\sqrt{\sigma_B^2+\epsilon}}
\]

This transforms the activations to approximately zero mean and unit variance.

### Step 4: Scale and Shift

Batch Normalization introduces two learnable parameters:

\[
y_i = \gamma\hat{x}_i+\beta
\]

Where:

- `γ` (Gamma) = Learnable scaling parameter.
- `β` (Beta) = Learnable shifting parameter.
- `ε` (Epsilon) = Small constant to avoid division by zero.

**Why are Gamma and Beta required?**

Normalization may restrict the distribution of activations. Gamma and Beta allow the network to learn the appropriate scale and shift, so it can preserve useful representations.

---

## 5. Batch Normalization During Training

During training, Batch Normalization uses the mean and variance of the current mini-batch.

The process is:

1. Take a mini-batch of training samples.
2. Calculate its mean and variance.
3. Normalize the activations.
4. Apply the learnable scale (Gamma) and shift (Beta).
5. Pass the normalized activations to the next layer.
6. Update the learnable parameters through backpropagation.
7. Maintain running estimates of the mean and variance.

The running mean and variance are updated using an exponential moving average.

\[
RunningMean = (1-momentum)\times RunningMean
+ momentum\times BatchMean
\]

\[
RunningVariance = (1-momentum)\times RunningVariance
+ momentum\times BatchVariance
\]

Here, `momentum` represents the contribution of the current batch statistics.

---

## 6. Batch Normalization During Testing (Inference)

**An important difference is that Batch Normalization behaves differently during training and testing.**

During testing, we generally do not have multiple training samples in a mini-batch, and predictions should not depend on other test samples.

Therefore, Batch Normalization does not calculate the mean and variance from the current test batch.

Instead, it uses the running mean and running variance accumulated during training.

### Testing Process:

1. Take the test input.
2. Use the running mean calculated during training.
3. Use the running variance calculated during training.
4. Normalize the input using these values.
5. Apply Gamma and Beta.
6. Pass the result to the next layer.

The formula becomes:

\[
y = \gamma\left(
\frac{x-RunningMean}
{\sqrt{RunningVariance+\epsilon}}
\right)+\beta
\]

**Important:**
- Training: Uses current mini-batch mean and variance.
- Testing: Uses running mean and running variance from training.
- Gamma and Beta: Used in both training and testing.

---

## 7. Advantages of Batch Normalization

1. **Faster Training:** Often allows neural networks to converge faster.
2. **Higher Learning Rate:** Can make training stable even with relatively higher learning rates.
3. **Improved Gradient Flow:** Helps reduce problems associated with poorly scaled activations.
4. **Less Sensitivity to Initialization:** Makes training less dependent on initial weight values.
5. **Regularization Effect:** Mini-batch statistics introduce some noise, which can provide a mild regularization effect.
6. **Training Stability:** Helps maintain more consistent activation scales during training.

---

## 8. Summary: Training vs Testing

| Training | Testing |
|---|---|
| Uses mini-batch mean. | Uses running mean. |
| Uses mini-batch variance. | Uses running variance. |
| Updates running statistics. | Does not update running statistics. |
| Gamma and Beta are used. | Gamma and Beta are used. |
| Model learns through backpropagation. | No weight learning during inference. |

---

## 9. Important Points to Remember

- Batch Normalization normalizes layer activations.
- It uses mini-batch statistics during training.
- It maintains running statistics for inference.
- Gamma and Beta are learnable parameters.
- Batch Normalization can improve optimization and training stability.
- It was originally motivated by the Internal Covariate Shift problem.

> **Note:** The original motivation for Batch Normalization was to reduce Internal Covariate Shift. However, later research suggests that its benefits are not fully explained by reducing Internal Covariate Shift alone.
