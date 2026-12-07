## What are Activation Functions?

In Artificial Neural Networks (ANNs), each neuron calculates a **weighted sum of its inputs and bias** and passes the resulting scalar value through a function called an **Activation Function** or **Transfer Function**.

If a neuron has `n` inputs, its output (activation) is calculated as:

### Mathematical Formula

\[
a = G(w_1x_1 + w_2x_2 + \cdots + w_nx_n + b)
\]

Where:
- `a` = Output (activation) of the neuron
- `G` = Activation function
- `w₁, w₂, ..., wₙ` = Weights associated with inputs
- `x₁, x₂, ..., xₙ` = Input values
- `b` = Bias

**In simple words:** An activation function determines whether a neuron should be activated and what output it should produce.

### Why Do We Need Activation Functions?

- Introduce non-linearity into the neural network.
- Help neural networks learn complex patterns.
- Enable networks to solve non-linear problems.
- Control the output of neurons within a specific range (depending on the activation function).
