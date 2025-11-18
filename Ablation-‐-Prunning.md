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

# Ablation Benchmark Summary

- Baseline loss: 5.5676
- Baseline perplexity: 261.80

| MLP Rate | Attn Rate | Abl Loss | Abl PPL | ΔLoss% | ΔPPL% |
|--------:|----------:|---------:|--------:|-------:|------:|
| 0.00 | 0.00 | 5.5676 | 261.80 | <span style="background-color:#ffffff;padding:0 6px;border-radius:4px;">+0.00%</span> | <span style="background-color:#ffffff;padding:0 6px;border-radius:4px;">+0.00%</span> |
| 0.00 | 0.10 | 5.5676 | 261.80 | <span style="background-color:#ffffff;padding:0 6px;border-radius:4px;">+0.00%</span> | <span style="background-color:#ffffff;padding:0 6px;border-radius:4px;">+0.00%</span> |
| 0.00 | 0.20 | 5.5282 | 251.69 | <span style="background-color:#fbfdfb;padding:0 6px;border-radius:4px;">-0.71%</span> | <span style="background-color:#ebf6ee;padding:0 6px;border-radius:4px;">-3.86%</span> |
| 0.00 | 0.30 | 5.9102 | 368.77 | <span style="background-color:#fbe2df;padding:0 6px;border-radius:4px;">+6.15%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+40.86%</span> |
| 0.00 | 0.40 | 6.3350 | 563.95 | <span style="background-color:#f7beb9;padding:0 6px;border-radius:4px;">+13.78%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+115.41%</span> |
| 0.00 | 0.50 | 6.5851 | 724.23 | <span style="background-color:#f5a9a2;padding:0 6px;border-radius:4px;">+18.28%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+176.63%</span> |
| 0.00 | 0.60 | 6.4790 | 651.32 | <span style="background-color:#f6b2ac;padding:0 6px;border-radius:4px;">+16.37%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+148.78%</span> |
| 0.00 | 0.70 | 7.1292 | 1247.82 | <span style="background-color:#f07b71;padding:0 6px;border-radius:4px;">+28.05%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+376.63%</span> |
| 0.00 | 0.80 | 6.6257 | 754.22 | <span style="background-color:#f5a59f;padding:0 6px;border-radius:4px;">+19.00%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+188.09%</span> |
| 0.00 | 0.90 | 7.4714 | 1757.05 | <span style="background-color:#ed5e52;padding:0 6px;border-radius:4px;">+34.19%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+571.15%</span> |
| 0.00 | 1.00 | 8.0805 | 3230.94 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+45.14%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1134.13%</span> |
| 0.10 | 0.00 | 5.6369 | 280.59 | <span style="background-color:#fef9f8;padding:0 6px;border-radius:4px;">+1.25%</span> | <span style="background-color:#fbddda;padding:0 6px;border-radius:4px;">+7.18%</span> |
| 0.10 | 0.10 | 5.4922 | 242.79 | <span style="background-color:#f8fcf9;padding:0 6px;border-radius:4px;">-1.35%</span> | <span style="background-color:#daefdf;padding:0 6px;border-radius:4px;">-7.26%</span> |
| 0.10 | 0.20 | 5.8553 | 349.08 | <span style="background-color:#fce6e4;padding:0 6px;border-radius:4px;">+5.17%</span> | <span style="background-color:#ed6256;padding:0 6px;border-radius:4px;">+33.34%</span> |
| 0.10 | 0.30 | 6.5115 | 672.83 | <span style="background-color:#f6afa9;padding:0 6px;border-radius:4px;">+16.95%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+157.00%</span> |
| 0.10 | 0.40 | 6.0169 | 410.29 | <span style="background-color:#fad9d6;padding:0 6px;border-radius:4px;">+8.07%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+56.72%</span> |
| 0.10 | 0.50 | 6.8633 | 956.51 | <span style="background-color:#f29189;padding:0 6px;border-radius:4px;">+23.27%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+265.36%</span> |
| 0.10 | 0.60 | 6.9985 | 1094.95 | <span style="background-color:#f1867d;padding:0 6px;border-radius:4px;">+25.70%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+318.24%</span> |
| 0.10 | 0.70 | 7.3422 | 1544.14 | <span style="background-color:#ee695e;padding:0 6px;border-radius:4px;">+31.87%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+489.82%</span> |
| 0.10 | 0.80 | 8.1300 | 3394.71 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+46.02%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1196.68%</span> |
| 0.10 | 0.90 | 8.4862 | 4847.62 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+52.42%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1751.66%</span> |
| 0.10 | 1.00 | 8.1565 | 3486.13 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+46.50%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1231.60%</span> |
| 0.20 | 0.00 | 5.4699 | 237.45 | <span style="background-color:#f6fbf7;padding:0 6px;border-radius:4px;">-1.75%</span> | <span style="background-color:#cfead7;padding:0 6px;border-radius:4px;">-9.30%</span> |
| 0.20 | 0.10 | 5.9484 | 383.15 | <span style="background-color:#fbdedc;padding:0 6px;border-radius:4px;">+6.84%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+46.35%</span> |
| 0.20 | 0.20 | 5.8623 | 351.54 | <span style="background-color:#fce6e4;padding:0 6px;border-radius:4px;">+5.29%</span> | <span style="background-color:#ed5d51;padding:0 6px;border-radius:4px;">+34.28%</span> |
| 0.20 | 0.30 | 6.3002 | 544.70 | <span style="background-color:#f8c1bc;padding:0 6px;border-radius:4px;">+13.16%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+108.06%</span> |
| 0.20 | 0.40 | 6.5692 | 712.83 | <span style="background-color:#f5aaa4;padding:0 6px;border-radius:4px;">+17.99%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+172.28%</span> |
| 0.20 | 0.50 | 6.6197 | 749.74 | <span style="background-color:#f5a69f;padding:0 6px;border-radius:4px;">+18.90%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+186.38%</span> |
| 0.20 | 0.60 | 6.6783 | 794.94 | <span style="background-color:#f4a19a;padding:0 6px;border-radius:4px;">+19.95%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+203.65%</span> |
| 0.20 | 0.70 | 6.8738 | 966.61 | <span style="background-color:#f29088;padding:0 6px;border-radius:4px;">+23.46%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+269.22%</span> |
| 0.20 | 0.80 | 6.9043 | 996.52 | <span style="background-color:#f28e85;padding:0 6px;border-radius:4px;">+24.01%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+280.64%</span> |
| 0.20 | 0.90 | 8.5184 | 5005.88 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+53.00%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1812.11%</span> |
| 0.20 | 1.00 | 8.3101 | 4064.59 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+49.26%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1452.56%</span> |
| 0.30 | 0.00 | 5.9178 | 371.60 | <span style="background-color:#fbe1df;padding:0 6px;border-radius:4px;">+6.29%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+41.94%</span> |
| 0.30 | 0.10 | 6.1629 | 474.80 | <span style="background-color:#f9ccc9;padding:0 6px;border-radius:4px;">+10.69%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+81.36%</span> |
| 0.30 | 0.20 | 6.0664 | 431.13 | <span style="background-color:#fad4d1;padding:0 6px;border-radius:4px;">+8.96%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+64.68%</span> |
| 0.30 | 0.30 | 6.3024 | 545.90 | <span style="background-color:#f8c0bc;padding:0 6px;border-radius:4px;">+13.20%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+108.52%</span> |
| 0.30 | 0.40 | 6.3131 | 551.76 | <span style="background-color:#f7c0bb;padding:0 6px;border-radius:4px;">+13.39%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+110.76%</span> |
| 0.30 | 0.50 | 7.7999 | 2440.37 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+40.10%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+832.15%</span> |
| 0.30 | 0.60 | 7.2992 | 1479.13 | <span style="background-color:#ee6c61;padding:0 6px;border-radius:4px;">+31.10%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+464.98%</span> |
| 0.30 | 0.70 | 6.7118 | 822.08 | <span style="background-color:#f49e97;padding:0 6px;border-radius:4px;">+20.55%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+214.01%</span> |
| 0.30 | 0.80 | 7.7898 | 2415.76 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+39.91%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+822.75%</span> |
| 0.30 | 0.90 | 8.6608 | 5772.19 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+55.56%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+2104.81%</span> |
| 0.30 | 1.00 | 8.8252 | 6803.64 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+58.51%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+2498.80%</span> |
| 0.40 | 0.00 | 6.3949 | 598.81 | <span style="background-color:#f7b9b3;padding:0 6px;border-radius:4px;">+14.86%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+128.73%</span> |
| 0.40 | 0.10 | 6.4718 | 646.68 | <span style="background-color:#f6b2ac;padding:0 6px;border-radius:4px;">+16.24%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+147.01%</span> |
| 0.40 | 0.20 | 6.3317 | 562.09 | <span style="background-color:#f7beb9;padding:0 6px;border-radius:4px;">+13.72%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+114.70%</span> |
| 0.40 | 0.30 | 7.2308 | 1381.33 | <span style="background-color:#ef7268;padding:0 6px;border-radius:4px;">+29.87%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+427.63%</span> |
| 0.40 | 0.40 | 6.9473 | 1040.32 | <span style="background-color:#f18a81;padding:0 6px;border-radius:4px;">+24.78%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+297.37%</span> |
| 0.40 | 0.50 | 7.3192 | 1509.05 | <span style="background-color:#ee6b60;padding:0 6px;border-radius:4px;">+31.46%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+476.41%</span> |
| 0.40 | 0.60 | 7.6693 | 2141.64 | <span style="background-color:#eb4d40;padding:0 6px;border-radius:4px;">+37.75%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+718.05%</span> |
| 0.40 | 0.70 | 7.5675 | 1934.30 | <span style="background-color:#ec5649;padding:0 6px;border-radius:4px;">+35.92%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+638.85%</span> |
| 0.40 | 0.80 | 7.8434 | 2548.79 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+40.88%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+873.56%</span> |
| 0.40 | 0.90 | 9.1573 | 9483.37 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+64.48%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+3522.38%</span> |
| 0.40 | 1.00 | 9.0711 | 8700.40 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+62.93%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+3223.31%</span> |
| 0.50 | 0.00 | 6.8557 | 949.27 | <span style="background-color:#f2928a;padding:0 6px;border-radius:4px;">+23.14%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+262.59%</span> |
| 0.50 | 0.10 | 7.2969 | 1475.68 | <span style="background-color:#ee6d62;padding:0 6px;border-radius:4px;">+31.06%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+463.67%</span> |
| 0.50 | 0.20 | 6.9971 | 1093.44 | <span style="background-color:#f1867d;padding:0 6px;border-radius:4px;">+25.68%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+317.66%</span> |
| 0.50 | 0.30 | 7.0333 | 1133.77 | <span style="background-color:#f1837a;padding:0 6px;border-radius:4px;">+26.33%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+333.07%</span> |
| 0.50 | 0.40 | 7.6496 | 2099.79 | <span style="background-color:#eb4f42;padding:0 6px;border-radius:4px;">+37.40%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+702.06%</span> |
| 0.50 | 0.50 | 8.2215 | 3720.17 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+47.67%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1321.00%</span> |
| 0.50 | 0.60 | 7.8324 | 2521.01 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+40.68%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+862.96%</span> |
| 0.50 | 0.70 | 7.6774 | 2159.07 | <span style="background-color:#eb4c3f;padding:0 6px;border-radius:4px;">+37.90%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+724.70%</span> |
| 0.50 | 0.80 | 8.0744 | 3211.25 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+45.03%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1126.61%</span> |
| 0.50 | 0.90 | 8.4643 | 4742.59 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+52.03%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1711.54%</span> |
| 0.50 | 1.00 | 9.4089 | 12197.00 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+69.00%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+4558.91%</span> |
| 0.60 | 0.00 | 7.8921 | 2676.17 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+41.75%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+922.22%</span> |
| 0.60 | 0.10 | 8.3983 | 4439.33 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+50.84%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1595.70%</span> |
| 0.60 | 0.20 | 7.5916 | 1981.48 | <span style="background-color:#eb5447;padding:0 6px;border-radius:4px;">+36.35%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+656.87%</span> |
| 0.60 | 0.30 | 7.9349 | 2792.96 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+42.52%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+966.83%</span> |
| 0.60 | 0.40 | 8.4939 | 4885.08 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+52.56%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1765.96%</span> |
| 0.60 | 0.50 | 8.1690 | 3529.92 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+46.73%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1248.33%</span> |
| 0.60 | 0.60 | 8.0289 | 3068.46 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+44.21%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1072.07%</span> |
| 0.60 | 0.70 | 9.3279 | 11246.96 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+67.54%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+4196.02%</span> |
| 0.60 | 0.80 | 8.7259 | 6160.48 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+56.73%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+2253.13%</span> |
| 0.60 | 0.90 | 9.1319 | 9245.87 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+64.02%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+3431.66%</span> |
| 0.60 | 1.00 | 9.1572 | 9482.50 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+64.47%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+3522.05%</span> |
| 0.70 | 0.00 | 8.1939 | 3618.68 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+47.17%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1282.24%</span> |
| 0.70 | 0.10 | 8.2519 | 3834.84 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+48.21%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1364.80%</span> |
| 0.70 | 0.20 | 9.4001 | 12089.67 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+68.84%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+4517.91%</span> |
| 0.70 | 0.30 | 7.3986 | 1633.77 | <span style="background-color:#ed6458;padding:0 6px;border-radius:4px;">+32.89%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+524.05%</span> |
| 0.70 | 0.40 | 8.9496 | 7705.14 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+60.75%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+2843.15%</span> |
| 0.70 | 0.50 | 9.4052 | 12151.62 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+68.93%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+4541.58%</span> |
| 0.70 | 0.60 | 10.5095 | 36663.70 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+88.76%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+13904.51%</span> |
| 0.70 | 0.70 | 9.1558 | 9469.48 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+64.45%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+3517.08%</span> |
| 0.70 | 0.80 | 8.4127 | 4503.76 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+51.10%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1620.31%</span> |
| 0.70 | 0.90 | 9.2613 | 10523.08 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+66.34%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+3919.52%</span> |
| 0.70 | 1.00 | 9.9649 | 21266.09 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+78.98%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+8023.05%</span> |
| 0.80 | 0.00 | 9.0007 | 8108.95 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+61.66%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+2997.39%</span> |
| 0.80 | 0.10 | 8.4465 | 4658.91 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+51.71%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1679.57%</span> |
| 0.80 | 0.20 | 9.0112 | 8194.59 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+61.85%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+3030.11%</span> |
| 0.80 | 0.30 | 10.5121 | 36757.74 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+88.81%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+13940.43%</span> |
| 0.80 | 0.40 | 8.9938 | 8052.74 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+61.54%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+2975.92%</span> |
| 0.80 | 0.50 | 11.4990 | 98618.25 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+106.54%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+37569.41%</span> |
| 0.80 | 0.60 | 9.3273 | 11240.74 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+67.53%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+4193.65%</span> |
| 0.80 | 0.70 | 9.7420 | 17017.19 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+74.98%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+6400.09%</span> |
| 0.80 | 0.80 | 10.3654 | 31743.64 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+86.18%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+12025.18%</span> |
| 0.80 | 0.90 | 10.1344 | 25194.24 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+82.02%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+9523.50%</span> |
| 0.80 | 1.00 | 10.3983 | 32804.82 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+86.77%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+12430.52%</span> |
| 0.90 | 0.00 | 9.9998 | 22021.37 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+79.61%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+8311.55%</span> |
| 0.90 | 0.10 | 9.4676 | 12934.05 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+70.05%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+4840.45%</span> |
| 0.90 | 0.20 | 10.6666 | 42899.30 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+91.58%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+16286.33%</span> |
| 0.90 | 0.30 | 11.5430 | 103051.60 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+107.33%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+39262.83%</span> |
| 0.90 | 0.40 | 12.0026 | 163183.24 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+115.58%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+62231.43%</span> |
| 0.90 | 0.50 | 11.1758 | 71379.19 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+100.73%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+27164.85%</span> |
| 0.90 | 0.60 | 11.4893 | 97667.30 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+106.36%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+37206.18%</span> |
| 0.90 | 0.70 | 11.6866 | 118962.95 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+109.90%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+45340.52%</span> |
| 0.90 | 0.80 | 12.0576 | 172400.96 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+116.57%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+65752.34%</span> |
| 0.90 | 0.90 | 11.8127 | 134961.86 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+112.17%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+51451.65%</span> |
| 0.90 | 1.00 | 10.5970 | 40014.26 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+90.33%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+15184.33%</span> |
| 1.00 | 0.00 | 11.2223 | 74775.98 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+101.56%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+28462.33%</span> |
| 1.00 | 0.10 | 11.2223 | 74775.98 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+101.56%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+28462.33%</span> |
| 1.00 | 0.20 | 12.5489 | 281779.68 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+125.39%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+107531.96%</span> |
| 1.00 | 0.30 | 13.9924 | 1193482.33 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+151.32%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+455776.86%</span> |
| 1.00 | 0.40 | 11.6595 | 115781.30 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+109.42%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+44125.22%</span> |
| 1.00 | 0.50 | 12.9037 | 401804.00 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+131.77%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+153377.89%</span> |
| 1.00 | 0.60 | 11.6849 | 118770.30 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+109.87%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+45266.93%</span> |
| 1.00 | 0.70 | 15.0481 | 3429944.81 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+170.28%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+1310042.96%</span> |
| 1.00 | 0.80 | 13.0325 | 457021.37 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+134.08%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+174469.38%</span> |
| 1.00 | 0.90 | 13.7339 | 921599.29 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+146.68%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+351925.15%</span> |
| 1.00 | 1.00 | 12.6316 | 306070.00 | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+126.88%</span> | <span style="background-color:#ea4335;padding:0 6px;border-radius:4px;">+116810.18%</span> |
