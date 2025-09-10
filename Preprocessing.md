## ⚙️ Steps

1. **Load dataset**

   ```python
   dataset = load_dataset("klusai/ds-tf2-en-ro-3m", split="train")
   dataset = dataset.remove_columns([...])
   ```

   Keeps only the `translated_fable` column.

2. **Load tokenizer**

   * Uses custom unigram tokenizer (`PreTrainedTokenizerFast`).
   * Ensures `<pad>` token is defined.

3. **Tokenization**

   ```python
   def tokenize_function(examples):
       return tokenizer(..., return_attention_mask=False, return_token_type_ids=False)
   ```

   Produces only `input_ids` (no masks or type IDs).

4. **Grouping into fixed blocks**

   * Concatenates tokens into a long stream.
   * Splits into uniform **2048-token sequences**.
   * Each block becomes both `input_ids` and `labels`.

Grouping is necessary because most texts are short and variable in length.
If you train directly on them:

* batches get padded to the longest sequence → **lots of wasted tokens & GPU memory**
* the model only sees **short contexts**, not long dependencies.

By **concatenating and splitting into fixed 2048-token blocks**, you:

* remove almost all padding (efficient training)
* feed the model a **continuous stream of language** (better learning of long-range patterns)

👉 This is why all modern LMs use grouping during pretraining.


5. **Save to disk**

   ```python
   lm_dataset.save_to_disk("artifacts/ds-tf2-en-ro-3m-tokenized")
   ```

---

## 📦 Output

* Saved dataset at: `artifacts/ds-tf2-en-ro-3m-tokenized`
* Each sample:

  * `input_ids`: 2048 tokens
  * `labels`: same as `input_ids`

---

## ✅ Notes

* Keeps only the fields needed for LM training (`input_ids`, `labels`).
* Efficient, no wasted padding inside blocks.
* Ready for use with Hugging Face `Trainer`.

