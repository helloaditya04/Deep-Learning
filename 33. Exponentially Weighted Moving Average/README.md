# Exponentially Weighted Moving Average (EWMA)

## 1. Definition

**Exponentially Weighted Moving Average (EWMA)** is a technique used to calculate the average of past observations by assigning higher weights to recent values and exponentially decreasing weights to older values.

In Deep Learning, EWMA is commonly used in optimizers such as **Momentum, RMSprop, and Adam** to smooth gradient updates and make training more stable.

## 2. Mathematical Formula

$$
V_t = \beta V_{t-1} + (1-\beta)\theta_t
$$

**Where:**

- $V_t$ = Current exponentially weighted moving average.
- $V_{t-1}$ = Previous weighted average.
- $\theta_t$ = Current observation (gradient).
- $\beta$ = Decay rate (usually 0.9 or 0.99).

## 3. Working of EWMA

EWMA works by combining the current observation with the previous weighted average.

- Recent observations receive higher importance.
- Older observations receive exponentially decreasing importance.
- It maintains information from previous observations.
- It smooths sudden fluctuations in the data.

## 4. Example

Suppose we have the following gradient values:

$$
G_1 = 10,\quad G_2 = 20,\quad G_3 = 30
$$

Let:

$$
\beta = 0.9,\quad V_0 = 0
$$

**Step 1:**

$$
V_1 = 0.9(0) + 0.1(10) = 1
$$

**Step 2:**

$$
V_2 = 0.9(1) + 0.1(20) = 2.9
$$

**Step 3:**

$$
V_3 = 0.9(2.9) + 0.1(30) = 5.61
$$

Therefore, the exponentially weighted moving average is:

$$
\boxed{V_3 = 5.61}
$$

## 5. Bias Correction

Initially, EWMA may produce biased estimates because it starts with an initial value of zero.

To correct this bias, we use:

$$
\hat{V}_t = \frac{V_t}{1-\beta^t}
$$

**Where:**

- $\hat{V}_t$ = Bias-corrected moving average.
- $V_t$ = Uncorrected moving average.
- $\beta$ = Decay rate.
- $t$ = Current time step.

Bias correction is particularly important in the Adam optimizer.

## 6. Applications of EWMA in Optimizers

| Optimizer | Application |
|---|---|
| Momentum | Calculates the moving average of gradients. |
| RMSprop | Calculates the moving average of squared gradients. |
| Adam | Maintains moving averages of gradients and squared gradients. |

## 7. Advantages of EWMA

1. Smooths gradient updates.
2. Reduces fluctuations during training.
3. Gives more importance to recent observations.
4. Maintains information from previous gradients.
5. Helps improve optimization stability.

## 8. Conclusion

EWMA is an important technique in deep learning that calculates a weighted average of past observations, giving more importance to recent values. It helps optimizers such as Momentum, RMSprop, and Adam perform smoother and more stable updates.

**Key Point:** EWMA gives higher importance to recent values and exponentially decreases the importance of older values.
