- ## **We use the maximal pruning config under 30% loss to select the student model. (50% on mlp, 30% on attn, loss of 26-27% - benched on prunning)**
- ## **the student model also ties the embeeding and the lm head matrix (input and output encodings) - 16M tokens each.**

# **Student Model has a configuration of aprox. 26.45M parameters given these.**

---
<html><head></head><body><p>Below is a <strong>fully rewritten, unified distillation section</strong> that now includes a <strong>clear, structured comparison between the teacher and student models</strong>. It is ready for direct insertion into documentation, a paper, or a README.</p>
<p>Everything is rewritten cleanly so it reads as one consistent document.</p>
<hr>
<h1>Knowledge Distillation Overview</h1>
<p>This project compresses a mid-sized LLaMA-style teacher model (~51.65M parameters) into a highly optimized student model (~26.45M parameters) using logit-based knowledge distillation. The goal is to obtain a compact Transformer that approaches the teacher’s performance while being fast, deployable on edge devices, and comparable to our earlier Mamba-sized (~50M) baseline.</p>
<p>Distillation enables the student to inherit the teacher’s predictive behavior, probability structure, and linguistic generalization without requiring full-scale training from scratch.</p>
<hr>
<h1>Teacher vs. Student Model</h1>
<h2>Architectural Comparison</h2>

Property | Teacher | Student
-- | -- | --
Model Family | LLaMA-style Transformer | Heavily pruned LLaMA-style Transformer
Total Parameters | ~51.65M | ~26.45M
Layers | 6 | 6
Embedding Dimension | 512 | 384
Attention Heads | 8 | 6
Head Dimension | 64 | 64
MLP Size | 1365 | 1024 (≈50% pruned)
Vocabulary | 32k | 32k (shared tokenizer)
Position Encoding | RoPE (2048) | RoPE (2048)
Embedding Tying | Yes | Yes
Block Structure | Standard | Maximal-pruning: 30% attention, 50% MLP
Intended Role | Teacher generating high-quality distributions | Compressed, high-throughput student
Output Distribution | Full logits → reduced to top-k during preprocessing | Learns from teacher top-k logits


<h3>Interpretation</h3>
<ul>
<li>
<p>The <strong>distilled student</strong> achieves teacher-like behavior with far fewer parameters and far fewer training tokens.</p>
</li>
<li>
<p>The <strong>scratch model</strong> eventually reaches similar performance to our earlier <strong>20M-parameter Mamba model</strong>, but only after heavy compute and long stabilization phases.</p>
</li>
<li>
<p>Distillation effectively <em>skips</em> the expensive early learning curve and allows the student to converge extremely quickly.</p>
</li>
</ul>
<hr>
<h1>Final Summary</h1>
<ul>
<li>
<p>The <strong>teacher</strong>: a compact but expressive 51.65M-parameter LLaMA model providing high-quality soft targets.</p>
</li>
<li>
<p>The <strong>student</strong>: a highly pruned 26.45M-parameter LLaMA variant optimized for deployment.</p>
</li>
<li>
<p>Distillation enables the student to achieve nearly teacher-level performance while retaining the computational footprint of a small model.</p>
</li>
<li>
<p>Compared to a trained from-scratch 26.45M model, the distilled model is dramatically more sample-efficient, compute-efficient, and stable.</p>
</li>
</ul>
<hr>
<p>If you want, I can also generate:</p>
</body></html>