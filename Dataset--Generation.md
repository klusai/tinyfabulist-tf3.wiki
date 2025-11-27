We developed a large-scale automated framework for generating **3 million synthetic Romanian fables** targeted at early-childhood literacy (ages 4–7). The system is designed to balance narrative diversity with pedagogical consistency, while ensuring reproducible and scalable data creation.

---

## **1. Narrative Entity Taxonomy**

The core of the framework is a structured taxonomy of narrative components, organized into five categories:

1. **Main character**
2. **Setting / environment**
3. **Central challenge**
4. **Resolution / outcome**
5. **Moral / lesson**

Each category contains a curated list of ~30 options.
Together, these lists define a **controlled combinatorial space of possible story outlines**.

---

## **2. Combinatorial Scenario Construction**

The framework constructs narrative scenarios by forming **5-tuple combinations** across the entity categories (character × setting × challenge × resolution × moral).

This approach provides:

* **High diversity**, since the total number of possible combinations is very large
* **Systematic coverage**, as combinations span the full semantic space
* **Reproducibility**, achieved through deterministic, seeded sampling

From this combinatorial space, **3 million unique scenario templates** are selected for generation.

---

## **3. Controlled Prompting Strategy**

Each selected scenario is converted into a **structured natural-language prompt** describing the character, setting, conflict, resolution, and intended moral lesson.

The prompt additionally specifies:

* Age-appropriate vocabulary
* A target length (≈300 words)
* Requirements for narrative clarity, simplicity, and emotional accessibility
* A pedagogical framing emphasizing “show, don’t tell”

This ensures that the generated fables maintain **consistent narrative style and educational value**, independent of the underlying story components.

---

## **4. Language Model Generation**

A locally hosted, supervised-fine-tuned language model is used to generate the final fables.
The generation process is optimized to operate in **large batches**, allowing millions of samples to be produced efficiently.

The model conditions directly on the structured prompts, producing fully formed fables that integrate the specified narrative elements in a coherent and age-appropriate manner.

---

## **5. Large-Scale Dataset Assembly**

Generated fables are written to disk incrementally using a **sharded format**, where stories are grouped into small sequential files (e.g., 1,000 samples per shard).

This design provides:

* **Fault tolerance** (partial progress is preserved if generation is interrupted)
* **Ease of downstream preprocessing**
* **Compatibility with large-scale NLP training pipelines**

The final dataset consists of **3 million standalone fables**, each tied to a unique narrative configuration.

---

## **6. Intended Research Use**

The framework supports multiple research directions:

* Training or fine-tuning Romanian-language LLMs
* Studying narrative structure, creativity, and moral reasoning in language models
* Evaluating alignment in controlled storytelling contexts
* Developing curricula for early-childhood reading comprehension
* Benchmarking coherence and consistency across large model outputs

---

## **Summary**

This system combines **structured symbolic control** (entity combinatorics, prompt constraints) with **generative modeling** (LLM-based continuation) to produce a high-quality, large-scale synthetic dataset of educational fables.
The resulting corpus offers both **diversity** and **consistency**, making it suitable for training, evaluation, and alignment research on Romanian language models.