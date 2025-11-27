This section provides an overview of the architectural choices, preprocessing pipeline, training setup, and monitoring strategy used in pretraining the TF3 family of Romanian language models. The description abstracts away implementation details and focuses on reproducible methodology suitable for research presentation.

---

## **1. Model Architectures**

Two compact model variants were explored, each designed to sit near the 50M-parameter scale to enable efficient pretraining on mid-sized compute while maintaining adequate modeling capacity.

### **1.1 Mamba-based State-Space Model**

The first variant uses a recurrent **state-space architecture** inspired by Mamba.
Its configuration includes:

* A vocabulary size of 32k
* 512-dimensional hidden representations
* 18 layers
* State dimension of 64
* Lightweight convolutional mixing
* Expansion factor of 2

The final model contains approximately **49.5 million parameters**.

This architecture is selected for its strong performance on long-context modeling and efficiency in streaming inference.

---

### **1.2 LLaMA-style Causal Transformer**

The second variant adopts a **Transformer decoder** closely aligned with the LLaMA design philosophy, but scaled down for efficiency.

Characteristics include:

* 32k vocabulary
* 512-dimensional hidden size
* 6 decoder layers
* 8 attention heads
* 2048-token context window
* Standard rotary positional embeddings (RoPE)
* Reduced intermediate (MLP) dimension to fit the parameter target

This model also lies near the **50M parameter range**, allowing for direct comparison with the Mamba architecture under similar resource constraints.

Together, these two models enable an architectural study across state-space and attention-based paradigms at the same compute budget.

---

## **2. Preprocessing Pipeline**

All models are trained on the same standardized dataset to ensure comparability.

### **2.1 Tokenization**

A **custom unigram tokenizer** (32k vocabulary) is trained on the TF3 corpus.
Unigram is preferred due to Romanian’s morphological richness, providing more robust segmentation across inflected word forms.

### **2.2 Sequence Construction**

Tokenized text is grouped into **fixed-length 2048-token segments**, discarding or padding remainder sequences as needed.
This maximizes data packing efficiency and aligns with both model architectures’ context window.

### **2.3 Dataset Scale**

The final pretraining set contains approximately **961 million tokens**, corresponding to a ratio of roughly **20 tokens per model parameter**, consistent with contemporary scaling heuristics for models in the 50M range.

---

## **3. Training Configuration**

### **3.1 Optimization Setup**

Both models are trained using:

* A global batch equivalent to **16 sequences × 2048 tokens**, accumulated to emulate a batch of 32 when memory requires it
* Mixed precision (**bf16** where supported, otherwise fp16**)
* Linear learning-rate warmup of 500 steps
* Early stopping triggered by lack of improvement across three evaluations

This configuration balances stability, speed, and sample efficiency.

### **3.2 Framework**

Training is conducted using the **Hugging Face Transformers** library, ensuring standardized optimizer behavior, checkpointing, and evaluation routines across both architectures.

### **3.3 Hardware Requirements**

Although optimized to run on a range of GPUs, the configuration is tuned for devices with **≥24GB VRAM**, and achieves optimal speed on **A100/H100-class accelerators**.

---

## **4. Monitoring and Evaluation Strategy**

### **4.1 Instrumentation**

The full training run is logged to **Weights & Biases (wandb)**, recording:

* Loss curves
* Learning rate schedule
* Perplexity estimates
* Checkpoint quality over time

Evaluation occurs every **200 steps**, enabling close observation of convergence trends.

### **4.2 Checkpoint Selection**

Only the **best-performing model** on the validation set is preserved for downstream tasks, ensuring consistency in fine-tuning experiments.

---

## **5. Output Artifacts**

At the end of training:

* The trained model weights are stored in a structured checkpoint directory (e.g., `mamba-50M/`).
* The tokenizer is saved separately for reproducibility.
* Both architectures (Mamba and LLaMA-style Transformer) can be loaded directly with standard inference interfaces for subsequent evaluation, downstream finetuning, or generation experiments.

---

## **Summary**

This training pipeline demonstrates an efficient and scalable methodology for pretraining Romanian language models in the 50M-parameter regime.
By combining:

* a unified dataset and preprocessing strategy,
* two complementary architectures (state-space vs Transformer),
* rigorous monitoring and checkpoint selection,
* and standardized optimization practices,

the framework supports comparative architectural research and forms the foundation for the subsequent components of the TF3 project, including evaluation, quantization, pruning, and instruction tuning.