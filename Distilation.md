You take a large **teacher model** (50M Mamba) and a smaller **student model** (~10M).
On unlabeled text:

1. **Teacher outputs logits** → probability distribution over next tokens.
2. **Student outputs logits** for the same input.
3. **Loss** = KL divergence between teacher and student distributions (with temperature).
4. **Update student weights** to minimize this difference.
5. Teacher stays frozen.

Goal: make the student imitate the teacher’s behavior, keeping most performance with far fewer parameters.

---

## 1. Teacher and student logits

For a given tokenized sequence (x):

* Teacher produces logits (z_t \in \mathbb{R}^{V})
* Student produces logits (z_s \in \mathbb{R}^{V})
  where (V) = vocabulary size.

---

## 2. Softmax with temperature

We turn logits into probability distributions:
[
p_t(i) = \frac{\exp(z_t(i) / \tau)}{\sum_j \exp(z_t(j) / \tau)}
]
[
p_s(i) = \frac{\exp(z_s(i) / \tau)}{\sum_j \exp(z_s(j) / \tau)}
]

* (\tau) = **temperature**.
* If (\tau = 1), it’s normal softmax.
* If (\tau > 1), the distribution is softer (less peaked), exposing more information about “secondary” token choices.

---

## 3. KL divergence loss

We want the student’s distribution (p_s) to match the teacher’s (p_t).
The **Kullback–Leibler divergence** is:
[
KL(p_t ,|, p_s) = \sum_{i=1}^V p_t(i) , \log \frac{p_t(i)}{p_s(i)}.
]

In PyTorch, this is implemented as:
[
L = \tau^2 \cdot KL\big(, \text{softmax}(z_t/\tau) ;|; \text{softmax}(z_s/\tau) ,\big).
]

* The factor (\tau^2) is standard in distillation to correct for scaling introduced by temperature.

---

## 4. What the student learns

* Instead of only learning “the correct token” (hard label), the student learns the **whole probability distribution** the teacher assigns.
* Example:
  Teacher might say: “next word” = {**dog: 0.7**, cat: 0.2, horse: 0.05, …}.
  Ground-truth label would only tell you “dog = 1, others = 0”.
* With KL loss, the student learns that *cat is a plausible alternative*, which carries richer information.

---

## 5. Training objective

For each training batch, the script minimizes:
[
L = \frac{1}{B} \sum_{b=1}^B \tau^2 \cdot \sum_{i=1}^V p_t^{(b)}(i) ,\log \frac{p_t^{(b)}(i)}{p_s^{(b)}(i)}
]
where (B) = batch size.

---

## 6. Outcome

* **Teacher**: frozen, provides soft targets.
* **Student**: updates weights to approximate teacher’s probability distribution over tokens.
* **Effect**: Student mimics teacher behavior while using fewer parameters → faster, smaller, cheaper.
