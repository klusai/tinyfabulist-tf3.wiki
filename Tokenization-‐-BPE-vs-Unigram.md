### 1. BPE Strategy (Byte-Pair Encoding)

* **Basic idea**: starts from individual characters and makes **successive merges** of the most frequent pairs.

* Example:

  * Initial corpus: `c o p i l u l u i`
  * If `lu` appears often → merge it into `lu`.
  * If `copi` appears often → merge it into `copi`.

* In the end you get a subword vocabulary.

* **Properties**:

  * Greedy → always merges the most frequent pairs without revisiting decisions.
  * The result is **deterministic**: each word has a single segmentation.
  * Advantage: produces larger tokens for frequent words → shorter sequences.
  * Disadvantage: for languages with many inflections (Romanian), it may split an unknown word into small and inconsistent pieces.

---

### 2. Unigram Strategy

* **Basic idea**: starts from a large vocabulary of candidate subwords and trains a **probabilistic model**.

* At each step it eliminates tokens that contribute little probability and keeps only the optimal subset.

* During segmentation: a word can be broken down in **several possible ways**, and the algorithm chooses the segmentation with the highest probability.

* Example:

  * `copilului` (“of the child”) can be:

    * `copil` + `ului`
    * `co` + `pilului`
  * The model picks the variant that best explains the data.

* **Properties**:

  * Not greedy, uses a probabilistic criterion.
  * Supports **regularization** (chooses alternative segmentations during training → more robust).
  * Generalizes better to rare/unseen forms.

---

## 3. Why Unigram is Beneficial for Romanian

Romanian = a **highly inflectional language** → many endings and derived forms:

* `copil` → `copilul`, `copilului`, `copiilor`, `copiii`.
* `merge` → `merg`, `mergem`, `mergeți`, `mergeam`, `mergeasem`.

**BPE**:

* Might have a separate token for `copilului` (a single token).
* But for `copiilor` → another complete token.
* Result: a vocabulary loaded with specific forms → weak generalization.

**Unigram**:

* Tends to keep the root `copil` + suffixes `-ul`, `-ului`, `-ilor`.
* The model recognizes the morphological structure → can understand inflections better.
* If it encounters a new word, it can compose it from root + suffixes it already knows.

---

### 4. Practical Advantage

* **BPE** = shorter sequences, but the model doesn’t “learn” inflection → must memorize each form.
* **Unigram** = slightly longer sequences, but with better generalization → the model learns the implicit morphological rules.

---

## ✅ **Conclusion**:

* **BPE** = efficiency at token level (fewer tokens), but weak at morphology.
* **Unigram** = slightly longer sequences, but **much better suited for inflectional languages** like Romanian, because it captures roots + affixes.

---

## **We choose Unigram because:**

* **If training a small/medium model (<1B parameters)**:

  * The difference can be visible → Unigram produces a more “morphological” vocabulary, which helps with coherence and generating correct forms.
  * Meaning it not only understands that `copilului` is valid, but can also generate correctly `copiilor`.

* **If training a very large model (>7B parameters)**:

  * The difference is smaller → the model has enough capacity to learn even with BPE.
  * BPE offers a speed advantage (fewer tokens).
