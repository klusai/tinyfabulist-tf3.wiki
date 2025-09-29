To shrink from **50M → 10M params** as cost-efficiently as possible, you should combine **structured ablation** (architectural changes) with a light fine-tune or distillation, instead of brute retraining from scratch many times. Here’s the plan:

---

## 1. Define the reduction budget

50M → 10M means an **80% cut**. You won’t get there with unstructured pruning alone (too sparse, too slow). You need **structural downsizing**: fewer layers, narrower hidden size, smaller state.

---

## 2. Structured ablation candidates

Mamba param count scales with:

* **Depth**: `num_hidden_layers` (linear with params).
* **Width**: `hidden_size` (quadratic with params in linear layers).
* **State size**: `state_size` (affects projections, smaller impact).

### Approximate contributions:

* Layers: halving depth halves params.
* Hidden size: halving width quarters params.

So to hit ~10M:

* Depth: from 18 → ~9.
* Hidden size: from 512 → ~256.
* State size: from 64 → ~32.

That gives ~8–12M depending on other constants.

---

## 3. Ablation experiments

Cheap to run because you just re-init configs:

1. **Layer ablation**

   * 18, 12, 9, 6 layers.
   * Evaluate param count + performance.
   * Pick sweet spot (~9).

2. **Width ablation**

   * Hidden = 512, 384, 256.
   * Run with fixed layers.
   * 256 likely needed for 10M target.

3. **State size ablation**

   * 64 → 32.
   * Minor effect but cheap gains.

---

## 4. Training strategy

* **Don’t retrain from scratch**. Too costly.
* **Use teacher forward KD** (your frozen 50M as teacher).
* Student = smaller config (~10M).
* Train student with KD + CE loss.
* Cost ≈ 1.3× student training alone.

---

## 5. Optional extra compression

* **Quantization (int8, int4)** for deployment speed/size, after training.
* **Small structured pruning** (10–20% neurons) if final model still >10M.

---

## 6. Evaluation

For each candidate:

* Count params.
* Measure perplexity / loss.
* Decide cutoff: "within X% of teacher performance."
* Report Pareto frontier (performance vs. params).

---

⚖️ **Most cost-efficient recipe for ~10M target:**

* 9 layers, hidden size 256, state size 32.
* Train via KD from your 50M.
* Skip unstructured pruning until after KD.

---

Here’s the cheapest and cleanest way to run **knowledge distillation (KD) training** for your 50M-param Mamba → ~10M student.

---

## 1. Build Teacher and Student

```python
import torch
from transformers import MambaForCausalLM, MambaConfig

# Load frozen teacher
teacher = MambaForCausalLM.from_pretrained("path/to/50M_model")
for p in teacher.parameters():
    p.requires_grad = False
teacher.eval()

# Build smaller student (~10M)
student_config = MambaConfig(
    vocab_size=teacher.config.vocab_size,
    hidden_size=256,          # reduced width
    num_hidden_layers=9,      # reduced depth
    state_size=32,            # smaller state
    expand=2,
    conv_kernel=4,
)
student = MambaForCausalLM(student_config)
```

---

## 2. Define KD Loss

```python
import torch.nn.functional as F

def kd_loss(student_logits, teacher_logits, labels, T=2.0, alpha=0.5):
    # Soft targets (teacher guidance)
    s_log_probs = F.log_softmax(student_logits / T, dim=-1)
    t_probs     = F.softmax(teacher_logits / T, dim=-1)
    kd = F.kl_div(s_log_probs, t_probs, reduction="batchmean") * (T * T)

    # Hard targets (dataset labels)
    ce = F.cross_entropy(
        student_logits.view(-1, student_logits.size(-1)),
        labels.view(-1),
        ignore_index=-100,  # skip padding
    )

    return alpha * ce + (1 - alpha) * kd
```

---

## 3. Training Loop

```python
optimizer = torch.optim.AdamW(student.parameters(), lr=1e-4)

for batch in dataloader:  # batch = {"input_ids", "labels"}
    input_ids, labels = batch["input_ids"], batch["labels"]

    # Teacher forward (no grad)
    with torch.no_grad():
        teacher_logits = teacher(input_ids).logits

    # Student forward
    student_logits = student(input_ids).logits

    # KD + CE loss
    loss = kd_loss(student_logits, teacher_logits, labels)

    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
```

---

## 4. Practical Notes

* **Teacher stays frozen**: only forward pass, no backprop.
* **Student is trained**: gradients flow only here.
* **Temperature (T=2–4)**: makes teacher probs “softer,” carries more info.
* **Alpha (0.5–0.7)**: balances CE vs. KD.
* **Batch size**: maximize GPU memory use (small model = you can push large batch).
* **Stop early**: KD usually converges faster than full training.

---

## 5. Cost efficiency

* Training cost ≈ *1.3× student alone*.
* If student is ~10M params, that’s ~5× smaller than your 50M.
* Runtime is hours, not days, even on mid GPUs.

---

⚖️ Outcome: Student ends up **close to teacher performance** but 5× smaller and cheaper to deploy.
