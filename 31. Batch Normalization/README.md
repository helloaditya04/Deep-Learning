
# Internal Covariate Shift

## What is Internal Covariate Shift?

**Internal Covariate Shift** refers to the change in the distribution of inputs to the hidden layers of a neural network during training due to updates in the weights and biases of previous layers.

In simple words, when the parameters of one layer change during training, its output distribution also changes. Consequently, the next layer receives inputs with a different distribution and needs to adapt continuously.

## How Does It Occur?

Consider a neural network with three hidden layers:

1. Layer 1 produces outputs based on its weights and biases.
2. During training, the weights of Layer 1 are updated through backpropagation.
3. These updates change the output distribution of Layer 1.
4. Layer 2 receives inputs with a changed distribution.
5. Layer 2 must continuously adapt to these changing inputs.

This phenomenon is known as **Internal Covariate Shift**.

## How to Reduce Internal Covariate Shift?

**Batch Normalization** is commonly used to normalize the activations of a layer using the mean and variance of a mini-batch.

### Batch Normalization Formula

**Step 1: Calculate the Mini-Batch Mean**

\[
\mu_B = \frac{1}{m}\sum_{i=1}^{m}x_i
\]

**Step 2: Calculate the Mini-Batch Variance**

\[
\sigma_B^2 = \frac{1}{m}\sum_{i=1}^{m}(x_i-\mu_B)^2
\]

**Step 3: Normalize the Inputs**

\[
\hat{x}_i = \frac{x_i-\mu_B}{\sqrt{\sigma_B^2+\epsilon}}
\]

Where:
- `m` = Number of samples in a mini-batch.
- `x_i` = Input activation.
- `μ_B` = Mini-batch mean.
- `σ_B²` = Mini-batch variance.
- `ε` = Small constant to avoid division by zero.

## Key Takeaway

- Internal Covariate Shift refers to changing input distributions of hidden layers during training.
- It occurs due to updates in the parameters of previous layers.
- Batch Normalization normalizes layer activations and can improve training stability.

> **Note:** Although Batch Normalization was originally motivated by reducing Internal Covariate Shift, its benefits are not fully explained by this idea alone.
