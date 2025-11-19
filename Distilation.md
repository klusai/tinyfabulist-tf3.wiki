- ## **We use the maximal pruning config under 30% loss to select the student model. (50% on mlp, 30% on attn, loss of 26-27%)**
- ## **the student model also ties the embeeding and the lm head matrix (input and output encodings) - 16M tokens each.**

# **Student Model has a configuration of aprox. 22M tokens given these.**

---

## Knowledge Distillation Method

To obtain a compact language model with competitive performance under severe parameter constraints (~20M parameters), we employed **teacher–student knowledge distillation**. The objective is to transfer the predictive behavior of a high-capacity **teacher** model (a full-scale LLaMA-style model) into a significantly smaller **student** model by minimizing the divergence between their output distributions over the vocabulary for each token.

### Teacher and Student Models

The teacher model is a pretrained LLaMA-based causal language model loaded from a frozen checkpoint (`artifacts/transformers`). The student model is parameterized using a reduced LLaMA configuration consisting of:

* 6 transformer blocks
* hidden dimension 384
* intermediate (MLP) size 1024
* 6 attention heads
* 32k vocabulary
* 2048 positional embeddings

This architecture yields a compact model suitable for downstream fine-tuning on edge devices or high-throughput inference scenarios.

### Training Data

Distillation uses a large corpus of Romanian–English translated fables (`ds-tf2-en-ro-3m`), from which the `translated_fable` field is extracted. All texts are tokenized with the same tokenizer used by the teacher to ensure exact vocabulary alignment. The dataset is batched using a dynamic padding strategy (up to 512 tokens), enabling efficient GPU utilization.

### Distillation Objective

The training objective combines **logit-level distillation** and **next-token supervised learning**, producing a hybrid loss function:

[
\mathcal{L} = \alpha , \mathcal{L}*{\text{KL}} + \beta , \mathcal{L}*{\text{CE}}
]

where:

* (\mathcal{L}_{\text{KL}}) encourages the student to match the teacher's predictive distribution,
* (\mathcal{L}_{\text{CE}}) stabilizes early learning by supervising the student directly on the next-token target,
* (\alpha = 1.0) and (\beta = 0.1) control the contribution of each term.

#### KL Divergence Loss (Soft Target Alignment)

For each input sequence, the teacher produces logits ( z^{(T)} \in \mathbb{R}^{L \times V} ) and the student produces logits ( z^{(S)} ). After applying softmax:

[
p_T = \text{softmax}(z^{(T)}), \quad
\log p_S = \log\text{softmax}(z^{(S)})
]

The KL term is:

[
\mathcal{L}*{\text{KL}}
= \text{KL}(p_T , || , p_S)
= \sum*{i=1}^{L} \sum_{v=1}^{V} p_T(i, v) , [\log p_T(i, v) - \log p_S(i, v)]
]

This term encourages the student to approximate the teacher’s full output distribution, not just the argmax token. This captures “dark knowledge,” such as inter-token relationships and relative probabilities that are not explicit in ground-truth labels.

#### Cross-Entropy Loss (Hard Target Stabilization)

To prevent degenerate convergence during early training, we add a small fraction of supervised next-token prediction using ground-truth tokens:

[
\mathcal{L}*{\text{CE}}
= - \sum*{i=1}^{L-1} \log p_S(i, y_{i+1})
]

Pad tokens are masked via `ignore_index`.

Although optional, this auxiliary loss improves gradient stability when the student is far from the teacher in parameter space, especially in the first epochs.

### Optimization

We train for 3 epochs using the AdamW optimizer with a fixed learning rate (2 \times 10^{-4}) and batch size 64. Teacher gradients are disabled throughout. Each batch performs one forward pass on the teacher (no gradient), one forward/backward pass on the student, and a parameter update.

### Model Deployment

Upon completion, the student’s parameters and tokenizer are saved to disk (`artifacts/transformers-distilled`). The resulting model retains the teacher’s linguistic and generative behavior while being significantly smaller and more computationally efficient.
