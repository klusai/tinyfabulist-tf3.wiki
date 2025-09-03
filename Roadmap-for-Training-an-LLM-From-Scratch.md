# **Stage 1 — Foundations**

1.  **Pick model size & goal**
    
    -   70M: educational, morphology demo, cheap to run.
        
    -   **1B: actually useful, but still manageable on small clusters.**
        
    -   7B+: research-lab scale only.
        
2.  **Estimate needs**
    
    -   **Training tokens ≈ 20× params**
        
    -   70M → ~1.5B-2B tokens
        
    -   **1B → ~20B tokens**
        

* * *

# **Stage 2 — Data**

1.  **Collect corpora**
    
    -   **General web text: OSCAR, Common Crawl**
        
    -   High-quality: Wikipedia, books, news
        
    -   Conversational: subtitles (OPUS)
        
    -   Domain-specific: legal, medical, scientific corpora
        
2.  **Clean & preprocess**
    
    -   **Deduplication (e.g. MinHash, exact matching)**
        
    -   **Language filtering (fastText, langid)**
        
    -   **Normalize (Unicode, punctuation, diacritics)**
        
    -   **Remove boilerplate (HTML, nav bars, ads)**
        
3.  **Split datasets**
    
    -   **Train (95%) / Validation (5%)**
        

* * *

# **Stage 3 — Tokenizer**

1.  **Train SentencePiece / BPE**
    
    -   **Vocab size: 32k–50k**
        
2.  **Verify**
    
    -   Check average tokens/word
        
    -   Ensure Romanian morphology isn’t split too badly
        

* * *

# **Stage 4 — Model Architecture**

Choose GPT-style decoder-only Transformer.

**Example configs:**

-   70M: 12 layers, hidden=512, heads=8, FFN=2048, context=1k
    
-   **1B: 24 layers, hidden=2048, heads=32, FFN=8192, context=2–4k**
    

1.2B = 12 × 24 × 2048²

**Frameworks:**

-   **Hugging Face Transformers + Accelerate/DeepSpeed**
    
-   Megatron-LM (optimized, complex)
    
-   nanoGPT (educational, minimal)
    

* * *

# **Stage 5 — Training**

1.  **Set objective**
    
    -   Causal LM: predict next token
        
2.  **Optimizer setup**
    
    -   AdamW (β1=0.9, β2=0.95)
        
    -   LR warmup + cosine decay
        
    -   Weight decay ~0.1
        
    -   Gradient clipping ~1.0
        
3.  **Precision**
    
    -   FP16 or BF16 for speed/memory
        
    -   Gradient checkpointing if memory tight
        
4.  **Batch size**
    
    -   Target ~1–2M tokens/step (accumulate if needed)
        
5.  **Scaling**
    
    -   FSDP or ZeRO (DeepSpeed) for multi-GPU
        
    -   Shard model + optimizer states
        

* * *

# **Stage 6 — Infrastructure & Time**

-   **70M model**
    
    -   Can train on 1×3090 in days–weeks with 2–3B tokens
        
    -   Cheap experiment
        
-   **1B model**
    
    -   Needs ~20B tokens
        
    -   _8×H100 → 2–3 days_ **(chatgpt estimation)**
        
    -   SfCompute → 500$ - 700$
        

* * *

# **Stage 7 — Evaluation**

1.  Track **loss / perplexity** on validation set
    
2.  Evaluate generation:
    
    -   Morphology
        
    -   Fluency
        
    -   Basic coherence
        
3.  Compare against multilingual baselines (mGPT, LLaMA-Ro fine-tuned)
    

* * *

# **Stage 8 — Instruction Tuning**

1.  Fine-tune with LoRA (on tinyfabulist2 dataset)
    

* * *

# **Stage 9 — Deployment**

1.  Quantize (4/8-bit) for CPU/edge use
    
2.  Serve with vLLM or llama.cpp
    
3.  Wrap in API (FastAPI, gRPC)s