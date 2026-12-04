# Weights

In a neural network, **weights** are the numerical parameters that determine how
strongly one neuron's output affects the next. They are the model's learned
"knowledge" — every capability (grammar, reasoning, factual associations) is
encoded in the specific values of billions of these numbers.

**How they work:**

Each neuron multiplies its inputs by corresponding weights, sums them, adds a
bias, and passes the result through an activation function:

```
output = (x₁ × w₁) + (x₂ × w₂) + ... + bias
```

- A **large positive** weight amplifies that input's influence
- A **negative** weight inverts it
- A weight **near zero** effectively ignores that input

**How they're learned:**

1. Weights start as small random values (predictions are noise)
2. The model makes a prediction → a loss function scores how wrong it was
3. **Backpropagation** computes how much each weight contributed to the error
4. An optimizer (e.g., Adam) nudges every weight slightly to reduce the error
5. Repeat millions/billions of times

**Key distinctions:**

| Term               | Meaning                                                                        |
|--------------------|--------------------------------------------------------------------------------|
| **Weight**         | A parameter that *multiplies* a signal                                         |
| **Bias**           | A parameter that *adds* an offset                                              |
| **Parameter**      | Umbrella term for all learned numbers (weights + biases + normalization stats) |
| **Hyperparameter** | Set *before* training (learning rate, batch size); not learned                 |

**Practical scale:** A 7-billion-parameter model stored at 16-bit precision
needs ~14 GB just to hold its weights. That's why "open-weight" models like
Llama publish multi-gigabyte files — those files *are* the model. The weights
are not a compressed or lossy representation of something more readable
underneath; they are the model itself.

> I visualize it like a fabric because for each neuron y = wx + B, which is the 
> equation for a line. I imagine the mesh formed by the neurons with each 
> neuron having its own slope.
