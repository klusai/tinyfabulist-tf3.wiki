# **What Pruning Means in This Context**

In your script, *pruning* is implemented as **ablating (disabling) parts of the network at inference time** by multiplying their outputs with a learned mask.
This is also known as **structured pruning via masking**.

The pipeline evaluates **how much of the model can be removed** while still maintaining acceptable performance (cross-entropy and perplexity).
This helps you discover **the smallest viable model capacity**, which directly maps to a reasonable **student model size** for distillation.

What you are doing is essentially:

> **Systematically turning off fractions of MLP neurons and attention heads, then measuring how much the model’s quality degrades.**

This is a standard research method for compressibility analysis.

---

# **What Components Are Being Pruned**

The script prunes two major structural components of a Transformer:

---

## **1. MLP Neuron Pruning (Intermediate Layer Pruning)**

Each transformer block contains an MLP (feedforward network) with an “intermediate size,” often 3–4× the hidden dimension.

Example:
For your 50M teacher, the MLP intermediate size is **1365**.

Your script implements:

### **MLP pruning = randomly zeroing out a % of the MLP neurons.**

Mechanism:

* Build a *mask* of size `[1, 1, intermediate_size]`.
* Randomly set some mask entries to **0** based on the `mlp_ablation_rate`.
* Multiply the hidden activations by this mask before projecting them back.

Effect:

* Those neurons become permanently inactive → *equivalent to pruning them out*.

Why this matters:

* MLPs hold most parameters in a transformer.
* Cutting neurons reduces theoretical parameter count proportionally.
* Evaluating the loss after disabling MLP neurons tells you how “wide” the student’s feedforward layers need to be.

---

## **2. Attention Head Pruning**

Each transformer layer has multiple self-attention heads.

Your script performs:

### **Attention pruning = disabling entire attention heads.**

Mechanism:

* Build a mask for each attention head.
* Expand that mask across the entire head dimension.
* Apply the mask to Q, K, V projection outputs.

Effect:

* Entire heads contribute nothing → effectively removed.

Why this matters:

* Attention heads often contain redundancy (some heads are unnecessary).
* Removing heads estimates how much multi-head attention capacity the student can safely shrink.
* Quality drop after head pruning correlates with how many heads your student architecture can use.

---

# **Why This Type of Pruning Matters for Student Size Estimation**

Pruning helps reveal **how compressible the teacher model is**.

If you apply pruning:

* **Small ablations** (10–30%) cause tiny loss increases
  → teacher has redundancy → student can be smaller.

* **Medium ablations** (30–50%) cause modest degradation
  → quality starts dropping → limits of compression.

* **Large ablations** (50–80%) cause sharp degradation
  → teacher is hitting structural capacity → student must be larger.

* **Extreme ablations** (80–100%) collapse the model
  → unrealistic student size.

This produces a **loss-vs-pruning curve**.

You then choose:

[
\textbf{student size} \approx \text{smallest pruned teacher that keeps } \Delta\text{loss} \le 0.3{-}0.5
]

This is exactly how model-compression research selects student capacities.

---

# **How Pruning Works in This Script (Operational Summary)**

1. **Load teacher model (50M).**

2. **Apply controlled ablation masks**:

   * MLP neurons masked → reduces effective width
   * Attention heads masked → reduces effective attention capacity

3. **Evaluate the pruned model** using many prompts:

   * cross-entropy
   * perplexity
   * sample generations

4. **Record the degradation** in loss and PPL.

5. **Build a table** summarizing:

   * MLP ablation rate
   * Attention ablation rate
   * Loss and perplexity
   * % degradation (Δloss%, Δppl%)

6. **Identify the acceptable compression region**:

   * lowest ablation rates where Δloss% ≤ ~20%
     → maps to a realistic smaller student

The entire grid search (0.0 to 1.0 for each ablation) helps you map out a **compression contour plot** of model sensitivity.

---

# **How to Interpret the Results**

After running the script, you will see:

* **Regions where pruning has little effect**
  → these layers are redundant → student model can be smaller.

* **Regions where pruning causes sudden spikes in loss**
  → capacity bottlenecks → these dimensions must be preserved in the student.

* **The boundary where model quality collapses**
  → defines the *minimum feasible student size*.

This tells you:

* how many attention heads to keep
* how wide the MLP should be
* how many neurons each student layer needs
* how aggressively you can shrink the architecture

---

# **Final Summary**

In this context, **pruning (ablation) is a way to simulate smaller model architectures without explicitly rebuilding them**, allowing you to:

* detect redundancy,
* measure compression tolerance,
* identify structural bottlenecks,
* and estimate the ideal student model size before training.

This makes your pruning grid search **a practical, empirical method for determining the optimal student model capacity**.