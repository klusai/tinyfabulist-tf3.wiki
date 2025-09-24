# 📝 Report: NER Dataset Building Pipeline

This pipeline prepares a **tokenized dataset** for fine-tuning BERT on Named Entity Recognition (NER). It consists of three main steps:

---

## 1. **Raw Dataset Collection & Annotation**

* **Input:**

  * A raw text corpus (`full_dataset.txt`).
  * An entity dictionary from `annotations.yaml` (lists of characters, locations).
* **Process:**

  * Text is processed with **Stanza** (tokenization, lemmatization, POS tagging).
  * Each word is labeled:

    * `"B-ENTITY"` if it matches a character lemma.
    * `"B-LOCATION"` if it matches a location lemma.
    * `"O"` otherwise.
* **Output:**

  * A **CoNLL file** (`ner_dataset.conll`), where each line = `word<TAB>label`.

---

## 2. **CoNLL → Hugging Face Dataset**

* **Input:** `ner_dataset.conll`.
* **Process:**

  * The file is parsed into sentences (list of words) and corresponding label sequences.
  * Labels are converted from strings (`"B-ENTITY"`) to integer IDs via a label map.
* **Output:**

  * A Hugging Face `Dataset` with two columns:

    * `"tokens"`: list of words.
    * `"ner_tags"`: list of integer labels.

---

## 3. **Tokenization & Label Alignment**

* **Input:** Hugging Face `Dataset`.
* **Process:**

  * Each sentence is tokenized with BERT’s tokenizer.
  * Word labels are aligned to subwords:

    * First subword gets the label.
    * Continuation subwords and special tokens get `-100` (ignored in loss).
  * Text columns (`tokens`, `ner_tags`) are removed since the model only uses encodings.
* **Output:**

  * A tokenized dataset with model-ready fields:

    * `"input_ids"`, `"attention_mask"`, `"labels"`.

---

# ✅ Final Result

A clean, tokenized dataset (`ner_dataset_tokenized/`) that can be directly used for fine-tuning **`bert-base-multilingual-cased`** with Hugging Face `Trainer`.

Alright — here’s a compact explanation of the **important details** in your dataset pipeline, focusing on what people should really know:

---

# ⚡ Key Details of the NER Dataset Pipeline

### 1. **Annotation is dictionary-driven + linguistically aware**

* Entities (characters, locations) come from a **YAML dictionary**.
* **Stanza** lemmatization + POS tagging is used → ensures *“vulpea”* and *“vulpei”* map to the same base form *“vulpe”*, and avoids tagging wrong senses (\*“peste” fish vs. *“peste” = over*).
* Output: **CoNLL format** → one word per line with a tag.

👉 **What to know:** Without lemmatization/POS filtering, the dataset would be noisy and confuse the model.

---

### 2. **Conversion to structured dataset**

* CoNLL is parsed into **Hugging Face Dataset** with:

  * `"tokens"` = list of words in sentence.
  * `"ner_tags"` = numeric labels mapped from `"O"`, `"B-ENTITY"`, `"B-LOCATION"`.
* This step makes the dataset usable in the Hugging Face ecosystem.

👉 **What to know:** The label mapping (`label2id`, `id2label`) is critical — the model doesn’t understand strings, only integers.

---

### 3. **Tokenization & label alignment**

* BERT splits words into **subwords** (e.g., `"vulpea"` → `["vulp", "##ea"]`).
* Labels must be aligned:

  * First subword keeps the word’s label.
  * Continuations + special tokens = `-100` (ignored in loss).
* After this, only `input_ids`, `attention_mask`, `labels` remain for training.

👉 **What to know:** If you don’t align labels properly, training will crash or the model will learn nonsense. This is the most error-prone step.

---

# ✅ Takeaway

* **Annotation** ensures correct entity recognition using linguistic tools.
* **Conversion** standardizes the dataset into Hugging Face format.
* **Tokenization & alignment** bridge the gap between word-level labels and BERT’s subword vocabulary.

Together, these steps guarantee the dataset is **clean, consistent, and ready for model training**.
