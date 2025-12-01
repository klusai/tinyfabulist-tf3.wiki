# **Cluster-Based Selection for High-Quality Fable SFT Data**

To train a small language model to generate structured fables, the dataset must be both clean and stylistically consistent. Large narrative corpora, however, contain substantial variability—ranging from high-quality stories to noisy translations or structurally incoherent texts.
A clustering-based selection approach addresses this by extracting only the most representative and consistent samples.

---

## **1. Embedding the Corpus**

Each narrative is transformed into a **semantic embedding**, placing all stories in a continuous vector space.
In this space, structurally and stylistically similar fables naturally cluster together.

**Figure 1 — Embedding Space of Narratives (conceptual)**

---

## **2. Clustering Narrative Styles**

Applying **k-means clustering** partitions the corpus into groups of similar narratives.
Each cluster captures a distinct storytelling pattern—e.g., moral-focused fables, descriptive stories, or character-driven arcs.

**Figure 2 — Cluster Structure (conceptual)**

---

## **3. Selecting Representative Samples**

For each cluster, the **centroid** serves as a prototype.
Samples closest to the centroid (highest similarity) are chosen, ensuring they reflect the dominant, clean narrative structure of their group.
This removes outliers, weak translations, and inconsistent styles.

---

## **4. Balanced Sampling**

A fixed number of top samples is taken from each cluster.
This produces a dataset that is:

* structurally consistent
* stylistically diverse
* free of noise
* well-suited for small-model SFT

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/2bb38767-ec66-45b6-8535-13065731c4c3" />


---

## **5. Result**

The final dataset offers controlled diversity and narrative coherence, enabling the model to learn stable fable structure while generalizing to new prompts.
