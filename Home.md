Here is the **cleaned, correctly-rendering Markdown version** with:

✔ no double-wrapped links
✔ uniform formatting
✔ no repeated bold blocks
✔ proper spacing
✔ headings rendered cleanly
✔ bullet points aligned
✔ GitHub-wiki-safe Markdown

You can paste this **directly** into the wiki.

---

# 🌌 TF3 Wiki Overview

Welcome to the **TF3 project wiki**, documenting the full lifecycle of TF3 model development — from tokenizer design to pretraining, evaluation, NER, quantization, pruning, distillation, SFT, and dataset generation.

---

# 1. 🎯 Motivation

## 1.1 Motivation

* **[[Motivation of tf3](https://github.com/klusai/tinyfabulist-tf3/wiki/Motivation-of-tf3)](https://github.com/klusai/tinyfabulist-tf3/wiki/Motivation-of-tf3)**
  Why TF3 exists and the core challenges in Romanian LLM training.

---

# 2. 🔤 Tokenization

## 2.1 Tokenization Strategy

* **[[Tokenizer — BPE vs Unigram](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization-%E2%80%90-BPE-vs-Unigram)](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization-%E2%80%90-BPE-vs-Unigram)**

## 2.2 Corpus Construction

* **[[Tokenizer — Building the Corpus](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization-%E2%80%90-Building-the-Corpus)](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization-%E2%80%90-Building-the-Corpus)**

## 2.3 Tokenizer Training

* **[[Tokenizer — Training](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization-%E2%80%90-Training)](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization-%E2%80%90-Training)**

👉 *Workflow:* corpus → strategy → SentencePiece → tokenizer evaluation

---

# 3. ⚙️ [Preprocessing](https://github.com/klusai/tinyfabulist-tf3/wiki/Preprocessing)

## 3.1 Preprocessing Pipeline

* **[Preprocessing](https://github.com/klusai/tinyfabulist-tf3/wiki/Preprocessing)**
  Normalization, filtering, and 2048-token block generation.

---

# 4. 🧠 Pretraining (Mamba 50M)

## 4.1 [Training](https://github.com/klusai/tinyfabulist-tf3/wiki/Training) Setup

* **[Training](https://github.com/klusai/tinyfabulist-tf3/wiki/Training)**

## 4.2 [Training Data Analysis](https://github.com/klusai/tinyfabulist-tf3/wiki/Training%E2%80%90Data)

* **[Training Data Analysis](https://github.com/klusai/tinyfabulist-tf3/wiki/Training%E2%80%90Data)**

---

# 5. 📊 Evaluation

## 5.1 Cross-Entropy & Perplexity

* **[[Evaluation — CE & PPL](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-CE-PPL)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-CE-PPL)**

## 5.2 Entity Coherence

* **[[Evaluation — Entity Coherence Measurement](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-Entity-Coherence-Measurement)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-Entity-Coherence-Measurement)**

## 5.3 Generation Throughput

* **[[Evaluation — Generation Throughput](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-Generation-Throughput)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-Generation-Throughput)**

## 5.4 LangTool

* **[[Evaluation — LangTool](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-LangTool)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-LangTool)**

## 5.5 LLM Evaluation

* **[[Evaluation — LLM](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-LLM)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-LLM)**

## 5.6 Model Storage Size

* **[[Evaluation — Model Storage Size](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-Model-Storage-Size)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-Model-Storage-Size)**

## 5.7 Summary of Results

* **[[Evaluation — Results](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-Results)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation-%E2%80%90-Results)**

---

# 6. 📝 NER Training

## 6.1 NER Dataset

* **[[NER — Dataset Building](https://github.com/klusai/tinyfabulist-tf3/wiki/NER-Model-%E2%80%90-Dataset-Building)](https://github.com/klusai/tinyfabulist-tf3/wiki/NER-Model-%E2%80%90-Dataset-Building)**

## 6.2 NER Training

* **[[NER — Training](https://github.com/klusai/tinyfabulist-tf3/wiki/NER-Model-%E2%80%90-Training)](https://github.com/klusai/tinyfabulist-tf3/wiki/NER-Model-%E2%80%90-Training)**

---

# 7. ⚡ [Quantization](https://github.com/klusai/tinyfabulist-tf3/wiki/Quantization)

## 7.1 Quantization Overview

* **[Quantization](https://github.com/klusai/tinyfabulist-tf3/wiki/Quantization)**

---

# 8. ✂️ [Pruning](https://github.com/klusai/tinyfabulist-tf3/wiki/Prunning)

## 8.1 Pruning Overview

* **[Pruning](https://github.com/klusai/tinyfabulist-tf3/wiki/Prunning)**

---

# 9. 🔁 [Distillation](https://github.com/klusai/tinyfabulist-tf3/wiki/Distilation)

## 9.1 Distillation Overview

* **[Distillation](https://github.com/klusai/tinyfabulist-tf3/wiki/Distilation)**

---

# 10. 🧩 [SFT](https://github.com/klusai/tinyfabulist-tf3/wiki/SFT) — Supervised Fine-Tuning

## 10.1 SFT Overview

* **[SFT](https://github.com/klusai/tinyfabulist-tf3/wiki/SFT)**

---

# 11. 🗃️ [Dataset Generation](https://github.com/klusai/tinyfabulist-tf3/wiki/Dataset-%E2%80%90-Generation) (Final Stage)

## 11.1 Dataset Generation

* **[Dataset Generation](https://github.com/klusai/tinyfabulist-tf3/wiki/Dataset-%E2%80%90-Generation)**

---

# 🧭 Full TF3 Journey

**Motivation → Tokenization → Preprocessing → Pretraining → Evaluation → NER Training → Quantization → Pruning → Distillation → SFT → Dataset Generation**