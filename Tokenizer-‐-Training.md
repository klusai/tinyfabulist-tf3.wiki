## **Why SentencePiece?**

-   Works on raw text (no pre-tokenization needed).
    
-   Language-agnostic (handles diacritics well).
    
-   Handles both BPE and **UNIGRAM**
    
-   Fast, reproducible, widely used in LLMs (T5, LLaMA, Mistral).
    
-   Easy to tune vocab size + coverage.
    


**In short: **efficient, universal, standard**.**

* * *

## **Unigram and BPE Code:**

```python
import os
from tokenizers import SentencePieceUnigramTokenizer, SentencePieceBPETokenizer

def train_bpe_tokenizer(output_path: str):
    tokenizer = SentencePieceBPETokenizer()

    tokenizer.train(    
            files=[INPUT_PATH],   
            vocab_size=32000,    
            min_frequency=5,    # filter rare junk
            special_tokens=["<pad>", "<unk>", "<bos>", "<eos>"],
            limit_alphabet=1000  # keep alphabet clean (avoid including weird rare Unicode chars)
    )

    json_out = os.path.join(output_path, f"bpe_tokenizer.json")
    tokenizer.save(json_out, pretty=True)

    print("Saved artifacts:")
    print(f"- HF BPE tokenizer JSON:   {json_out}")


def train_unigram_tokenizer(output_path: str):
    hf_tokenizer = SentencePieceUnigramTokenizer()
    hf_tokenizer.train(files=[INPUT_PATH], vocab_size=VOCAB_SIZE, special_tokens=["<pad>", "<unk>", "<bos>", "<eos>"])
    json_out = os.path.join(output_path, f"unigram_tokenizer.json")
    hf_tokenizer.save(json_out, pretty=True)

    print("Saved artifacts:")
    print(f"- HF Unigram tokenizer JSON:   {json_out}")
```

## **SentencePiece author’s recommendation for vocabulary size (Taku Kudo, 2018)**

-   For large corpora:
    
    -   English: ~32k
        
    -   Morphologically rich languages: 32k–64k
        
-   Emphasizes that vocabulary size should scale with **data size** and **model size**.
    

**Our context is pretty specific, so i choose vocab\_size = 32k.**

## **📊 Results - Tokenization Statistics**

```
tf3 bpe Tokenizer...
Average tokens per sentence: 304.89
Median tokens per sentence: 304.00
Max tokens per sentence: 887
Min tokens per sentence: 227

tf3 unigram Tokenizer
Total examples: 110901
Average tokens per sentence: 340.35
Median tokens per sentence: 339.00
Max tokens per sentence: 902
Min tokens per sentence: 243

Gemma Tokenizer...
Average tokens per sentence: 543.98
Median tokens per sentence: 542.00
Max tokens per sentence: 1001
Min tokens per sentence: 398
```

-   tf3 tokenizers are ~1.6 - 1.8× more efficient for Romanian than Gemma’s.
    

**Why this matters**

-   **Efficiency**: Models like SSMs/Transformers scale with sequence length (`O(L)` for SSMs, `O(L²)` for attention). Fewer tokens = faster training + inference.
    
-   **Context window**: With your pretrained tokenizers, a 2k context covers ~6–7 fables. With Gemma, the same 2k covers only ~3–4.
    
-   **Storage & memory**: Shorter tokenized sequences = fewer FLOPs, less VRAM.