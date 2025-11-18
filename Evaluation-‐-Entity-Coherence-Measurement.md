# **Entity Coherence Measurement via Lemmatized NER Entropy**

## **Abstract**

This work presents a computational method for quantifying entity coherence in Romanian text. Coherence is operationalized as the balance of entity mentions across a narrative or discourse segment. The method integrates a transformer-based Named Entity Recognition (NER) model with a morphological lemmatization pipeline and evaluates the distribution of entity lemmas using a normalized Shannon entropy measure. The resulting coherence score ranges from 0 to 1, where higher values indicate a more uniform distribution of entities and lower values signal dominance by a single referent. This metric provides a lightweight, language-aware diagnostic tool for narrative analysis, automatic story evaluation, and quality assessment of generated text.

---

## **1. Introduction**

Entity repetition patterns provide a strong signal about the structure and coherence of natural language texts. Narratives that rely excessively on a single entity typically exhibit reduced structural variety, whereas balanced texts reference multiple entities in a more evenly distributed manner. Measuring such balance quantitatively is useful in several contexts, including the evaluation of machine-generated stories, monitoring narrative drift in long-form generation, and identifying atypical discourse patterns.

The method described here focuses on Romanian text and addresses a key challenge: Romanian’s morphological richness. Without normalization, surface-form variation would obscure the true frequency of underlying entities. To mitigate this, the approach incorporates lemmatization before computing statistical measures.

---

## **2. Methodology**

### **2.1 Named Entity Recognition**

A transformer-based token classification model from the Hugging Face ecosystem is employed to identify named entities. The model operates at the subword level; therefore, a “first” aggregation strategy is applied to collapse subword predictions into unified token-level entities. This yields a collection of entity mentions extracted directly from the input text.

Formally, given a text sequence ( T ), the NER model produces a set of entity spans
[
E = {e_1, e_2, \dots, e_k}.
]

### **2.2 Lemmatization and Normalization**

Romanian morphological variation introduces multiple surface forms for the same underlying entity. To ensure that counts reflect conceptual entities rather than grammatical inflection, each entity token is passed through a Romanian Stanza pipeline performing tokenization, POS tagging, and lemmatization.

Each entity mention ( e_i ) is mapped to a lemma
[
\ell_i = \text{Lemma}(e_i).
]

This process collapses, for example, *koala*, *koalei*, and *koale* into a single canonical form.

### **2.3 Distribution Estimation**

The frequency distribution of entity lemmas is computed:

[
p_j = \frac{c_j}{\sum_{i=1}^{n} c_i}
]

where ( c_j ) is the count of lemma ( j ), and ( n ) is the number of distinct entity lemmas.

This distribution represents how evenly (or unevenly) the text refers to different entities.

### **2.4 Entropy-Based Coherence Score**

Shannon entropy is used to quantify distributional uniformity:

[
H = - \sum_{j=1}^{n} p_j \log_2 p_j.
]

Maximum entropy is obtained when all lemmas are equally frequent:

[
H_{\text{max}} = \log_2(n).
]

The coherence score is then normalized to the interval ([0,1]):

[
C =
\begin{cases}
\frac{H}{H_{\text{max}}}, & n > 1 \
1, & n = 1.
\end{cases}
]

A value near 1 indicates a balanced mention structure, while a value near 0 indicates that one entity overwhelmingly dominates the text. If the text contains no detected entities, the system returns ( C = 1 ) as a trivial uniform case.

---

## **3. Implementation Details**

The system is implemented in Python using:

* **Transformers** for NER
* **Stanza** for Romanian morphological processing
* **Counter** for frequency aggregation
* **Argparse** for reproducible CLI execution

The pipeline accepts arbitrary Romanian texts and a configurable NER model path. The output is a single coherence score printed to the console.

---

## **4. Applications**

The method can be applied to:

* evaluating coherence of machine-generated stories, essays, or summaries
* detecting narrative imbalance or entity overuse
* monitoring discourse structure in long-form generation systems
* comparative evaluation of NER models through entity-level distributional metrics
* assisting automated editing tools that analyze narrative clarity

Because the approach is computationally lightweight, it can be integrated into real-time pipelines or iterative text-generation loops.

---

## **5. Conclusion**

The presented method offers a principled and language-aware metric for evaluating entity coherence in Romanian texts. By combining NER with lemmatization and entropy-based analysis, it provides a robust measure that aligns linguistic normalization with statistical modeling. This makes it suitable both as a standalone analytic tool and as a component within larger NLP systems.