# 📝 Report: BERT NER Training Pipeline

This script fine-tunes **`bert-base-multilingual-cased`** for Named Entity Recognition (NER) on a custom Romanian dataset. The workflow covers dataset preparation, model setup, training configuration, and experiment tracking with Weights & Biases (wandb).

---

## 1. **Dataset**

* **Source:** Loaded from disk (`ner_dataset_tokenized/`).
* Pre-processed: `input_ids`, `attention_mask`, and `labels` aligned with BERT subwords.
* Split into **train (90%)** and **eval (10%)**.

👉 **Important:** Token-to-subword label alignment ensures training stability. Without it, the model would learn inconsistent signals.

---

## 2. **Model**

* Base: **`bert-base-multilingual-cased`** (110M params, supports Romanian).
* Configured for **5 labels**: `"O"`, `"B-ENTITY"`, `"I-ENTITY"`, `"B-LOCATION"`, `"I-LOCATION"`.
* Label mappings (`id2label`, `label2id`) guarantee correct interpretation during training, evaluation, and inference.

---

## 3. **Training Setup**

* **Hardware:** RTX 3050 Ti Mobile, **4 GB VRAM**.
* **Runtime:** Full training completed **in under 25 minutes**.
* **Batch size:** 4 (to fit GPU memory).
* **Gradient accumulation:** 4 → effective batch size = 16.
* **Learning rate:** 3e-5.
* **Epochs:** up to 10.
* **FP16 (mixed precision):** reduces memory footprint by \~40%.
* **Early stopping:** halts if no improvement after 2 eval rounds.
* **Data collator:** `DataCollatorForTokenClassification` pads both `input_ids` and `labels` dynamically.

👉 **Optimization tricks:** gradient accumulation + fp16 made it possible to train a 110M parameter model smoothly on limited VRAM.

---

## 4. **Experiment Tracking (wandb)**

* Integrated via `report_to="wandb"`.
* W\&B dashboard tracked:

  * Training & validation loss per epoch.
  * Hyperparameters (batch size, LR, accumulation).
  * System metrics (GPU utilization, runtime).
* Enables experiment comparison, reproducibility, and sharing with collaborators.

👉 **Juicy detail:** WandB makes it possible to re-run experiments with hyperparameter sweeps and monitor training in real time — crucial for resource-constrained setups.

---

## 5. **Outcome**

* Fine-tuned model stored in `bert-ner-model/`.
* Achieved convergence quickly (loss dropped below `0.01` by epoch 1).
* Ready for inference via Hugging Face `pipeline("ner")`.

---

# ✅ Key Takeaways

* Careful **dictionary-based annotation + Stanza lemmatization** gave clean training data.
* **RTX 3050 Ti (4 GB VRAM)** can handle BERT fine-tuning if optimized with **small batches, gradient accumulation, and fp16**.
* **Training finished in <25 minutes**, proving efficient even on consumer hardware.
* **wandb integration** turns training into a trackable, reproducible experiment instead of a black box.