## ⚙️ Model Config

```python
MambaConfig(
    vocab_size=32000,
    hidden_size=512,
    num_hidden_layers=18,
    state_size=64,
    expand=2,
    conv_kernel=4,
)
# ~49.55M parameters
```

---

## 🛠️ Preprocessing

1. Tokenize with custom unigram tokenizer.
2. Group into **2048-token blocks**.
3. Save with:

   ```python
   lm_dataset.save_to_disk("artifacts/ds-tf2-en-ro-3m-tokenized")
   ```

---

## 🚀 Training

* Framework: [[🤗 Transformers](https://huggingface.co/docs/transformers/index)](https://huggingface.co/docs/transformers/index)
* Batch: `16 × 2048 tokens` (accumulated to 32)
* Precision: `bf16` (or `fp16` if GPU doesn’t support bf16)
* Scheduler: linear LR warmup (`500` steps)
* Early stopping: stops if no improvement for **3 evals**

Run:

```bash
python train.py
```

---

## 📈 Monitoring

* Logs to **Weights & Biases (wandb)** by default.
* Evaluates every **200 steps**.
* Keeps the **best model** checkpoint.

---

## 📦 Output

* Trained model saved to `checkpoints/mamba-50M`.
* Can be loaded for inference with:

  ```python
  from transformers import MambaForCausalLM, PreTrainedTokenizerFast
  model = MambaForCausalLM.from_pretrained("checkpoints/mamba-50M")
  tokenizer = PreTrainedTokenizerFast(tokenizer_file=".../unigram_tokenizer.json")
  ```

---

## ✅ Notes

* Dataset size: \~961M tokens.
* Training target: balanced with \~50M params (≈20 tokens/parameter).
* Hardware: optimized for GPUs with ≥24GB VRAM (runs best on A100/H100).