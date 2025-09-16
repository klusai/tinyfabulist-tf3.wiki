# TF3 Wiki!

Welcome to the **TF3 project wiki**, documenting tokenizer design, preprocessing, and training of the Mamba-based language model.

---

## 🎯 Motivation of tf3

Why this project exists and the issues it addresses in Romanian LLM training.

* 📊 [Analysis of the ds-tf2-en-ro-3m dataset (split “test”)](https://github.com/klusai/tinyfabulist-tf3/wiki/Motivation-of-tf3)

---

## 📖 Tokenizer Documentation

Step-by-step guide to building and training a tokenizer, focused on Romanian text.

* **[Tokenizer ‐ BPE vs Unigram](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization-%E2%80%90-BPE-vs-Unigram)** — explains the two main strategies and why Unigram is generally better for morphologically rich languages (such as Romanian).
* **[Tokenizer ‐ Building the Corpus](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization-%E2%80%90-Building-the-Corpus)** — how to prepare and clean text data for training.
* **[Tokenizer ‐ Training](https://github.com/klusai/tinyfabulist-tf3/wiki/Tokenization-%E2%80%90-Training)** — practical setup with SentencePiece, including vocabulary size recommendations.

👉 Together, these pages show the **full workflow**: prepare corpus → choose strategy (BPE/Unigram) → train with SentencePiece → evaluate results.

--- 

## ⚙️ [Preprocessing](https://github.com/klusai/tinyfabulist-tf3/wiki/Preprocessing)

How raw Romanian text is transformed into **2048-token training blocks**.

* [Preprocessing](https://github.com/klusai/tinyfabulist-tf3/wiki/Preprocessing)

---

## 🏋️ [Training](https://github.com/klusai/tinyfabulist-tf3/wiki/Training)

Setup for training the **50M parameter Mamba model** on \~961M tokens.

* [Training](https://github.com/klusai/tinyfabulist-tf3/wiki/Training)
* [Training Data Analysis](https://github.com/klusai/tinyfabulist-tf3/wiki/Training%E2%80%90Data)

---

✨ With these sections, you can follow the full journey:
**Motivation → Tokenizer → Preprocessing → Training**.