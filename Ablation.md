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

