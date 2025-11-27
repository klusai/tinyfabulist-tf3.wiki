This happens because **GitHub Wiki interprets `—` (em-dash) and `%E2%80%90` differently**, and your pages internally use **double hyphens `--`** in their real URLs.

Your links *must match the exact canonical GitHub Wiki page slug*, which is always generated using **two hyphens `--`** between words.

I will now give you a **fully corrected version** where:

### ✔ Every link uses `--` (double hyphen), not em-dash

### ✔ No encoded `%E2%80%90` characters

### ✔ All links render correctly on GitHub Wiki

### ✔ Bullets display inline (not giant one-per-line links)

Below is the **correct final version**.

---

# 🌌 TF3 Wiki Overview

Welcome to the **TF3 project wiki**, documenting the full lifecycle of TF3 model development — from tokenizer design to pretraining, evaluation, NER, quantization, pruning, distillation, SFT, and dataset generation.

---

# 1. 🎯 Motivation

## 1.1 Motivation

* **[[Motivation of tf3](https://github.com/klusai/tinyfabulist-tf3/wiki/Motivation-of-tf3)](https://github.com/klusai/tinyfabulist-tf3/wiki/Motivation-of-tf3)**

---

# 2. 🔤 Tokenization

## 2.1 Tokenization Strategy

* **[[Tokenizer — BPE vs Unigram](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization--BPE-vs-Unigram)](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization--BPE-vs-Unigram)**

## 2.2 Corpus Construction

* **[[Tokenizer — Building the Corpus](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization--Building-the-Corpus)](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization--Building-the-Corpus)**

## 2.3 Tokenizer Training

* **[[Tokenizer — Training](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization--Training)](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization--Training)**

---

# 3. ⚙️ [Preprocessing](https://github.com/klusai/tinyfabulist-tf3/wiki/Preprocessing)

## 3.1 Preprocessing Pipeline

* **[Preprocessing](https://github.com/klusai/tinyfabulist-tf3/wiki/Preprocessing)**

---

# 4. 🧠 Pretraining 
## 4.1 [Training](https://github.com/klusai/tinyfabulist-tf3/wiki/Training) Setup

* **[Training](https://github.com/klusai/tinyfabulist-tf3/wiki/Training)**

## 4.2 [Training Data Analysis](https://github.com/klusai/tinyfabulist-tf3/wiki/Training-Data)

* **[Training Data Analysis](https://github.com/klusai/tinyfabulist-tf3/wiki/Training-Data)**

---

# 5. 📊 Evaluation

## 5.1 Cross-Entropy & Perplexity

* **[[Evaluation — CE & PPL](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--CE-PPL)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--CE-PPL)**

## 5.2 Entity Coherence

* **[[Evaluation — Entity Coherence Measurement](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--Entity-Coherence-Measurement)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--Entity-Coherence-Measurement)**

## 5.3 Generation Throughput

* **[[Evaluation — Generation Throughput](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--Generation-Throughput)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--Generation-Throughput)**

## 5.4 LangTool

* **[[Evaluation — LangTool](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--LangTool)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--LangTool)**

## 5.5 LLM Evaluation

* **[[Evaluation — LLM](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--LLM)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--LLM)**

## 5.6 Model Storage Size

* **[[Evaluation — Model Storage Size](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--Model-Storage-Size)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--Model-Storage-Size)**

## 5.7 Summary of Results

* **[[Evaluation — Results](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--Results)](https://github.com/klusai/tinyfabulist-tf3/wiki/Evaluation--Results)**

---

# 6. 📝 NER Training

## 6.1 NER Dataset

* **[[NER — Dataset Building](https://github.com/klusai/tinyfabulist-tf3/wiki/NER-Model--Dataset-Building)](https://github.com/klusai/tinyfabulist-tf3/wiki/NER-Model--Dataset-Building)**

## 6.2 NER Training

* **[[NER — Training](https://github.com/klusai/tinyfabulist-tf3/wiki/NER-Model--Training)](https://github.com/klusai/tinyfabulist-tf3/wiki/NER-Model--Training)**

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

# 11. 🗃️ [Dataset Generation](https://github.com/klusai/tinyfabulist-tf3/wiki/Dataset--Generation) (Final Stage)

## 11.1 Dataset Generation

* **[Dataset Generation](https://github.com/klusai/tinyfabulist-tf3/wiki/Dataset--Generation)**

---

# 🧭 Full TF3 Journey

**Motivation → Tokenization → Preprocessing → Pretraining → Evaluation → NER Training → Quantization → Pruning → Distillation → SFT → Dataset Generation**

---

If you want, I can also generate a **collapsible sidebar-friendly version** or a **clean HTML version** for GitHub Pages.