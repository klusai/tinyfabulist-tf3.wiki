# Cross-Entropy Loss and Perplexity

## 1. Cross-Entropy Loss (CE)

* **Definition:** Measures how far the predicted probability distribution is from the true one.

* **Formula (language modeling):**

  ```
  CE = - (1/N) * Σ log q(x_i)
  ```

  where:

  * `N` = number of tokens
  * `q(x_i)` = probability assigned to the correct token `x_i`

* **Interpretation:** Lower CE = model places higher probability on the correct tokens.

## 2. Perplexity (PPL)

* **Definition:** Exponential of cross-entropy, giving an intuitive measure of uncertainty.

* **Formula:**

  ```
  PPL = exp(CE)
  ```

* **Interpretation:**

  * PPL ≈ average number of “choices” the model considers at each step.
  * Example: PPL = 10 → model acts as if it has \~10 equally likely options.
  * Lower PPL = better predictions.

## 3. Why They Are Used for Base Model Evaluation

* **Cross-Entropy** is the exact training objective for most language models.
* **Perplexity** is easier to interpret and compare across models/datasets.
* Together, they quantify how well the model predicts text **before fine-tuning** or applying downstream tasks.