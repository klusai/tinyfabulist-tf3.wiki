## **1. LLM-Based Text Evaluation Module (Overview)**

This component performs fine-grained evaluation of Romanian text using a large language model (LLM) accessed via OpenRouter. It assesses fluency, coherence, and grammatical correctness at the line level and aggregates results into document-level metrics. The goal is to offer a higher-level linguistic assessment that is closer to human judgment compared to rule-based systems.

---

## **2. Evaluation Criteria**

The LLM produces structured scores according to three dimensions:

### **Fluency (0–100)**

Measures how natural the line sounds to a native Romanian speaker. It incorporates word order, idiomatic usage, and overall smoothness of phrasing.

### **Coherence (0–100)**

Assesses semantic consistency and logical meaning within the line. The model determines whether the sentence forms a clear, understandable statement or narrative fragment.

### **Grammatical Mistakes**

The model also identifies concrete linguistic errors, including:

* agreement mismatches
* incorrect conjugation or declension
* improper word selection
* punctuation and syntax mistakes

Each mistake includes positional information, a correction, and a short explanation.

These outputs are collected in a structured JSON format to ensure reproducibility and easy downstream processing.

---

## **3. Prompting Strategy and Model Interaction**

The system uses a single carefully designed prompt instructing the model to:

1. analyze Romanian text,
2. assign numeric fluency and coherence scores,
3. extract grammatical mistakes,
4. return valid JSON only.

A static system message defines the model as a Romanian language expert to improve consistency and reduce variability.

The evaluation uses:

* **temperature = 0.1** for deterministic behavior
* the **google/gemini-2.5-flash** model (configurable)

All JSON extraction is safeguarded by pattern matching and fallback parsing to ensure robust handling of the model output.

---

## **4. Line-Level Parallelization**

The system evaluates each text line independently. To reduce runtime, the module executes LLM requests concurrently using a thread pool:

* Up to **25 parallel workers**
* Thread-safe progress tracking
* Ordered result aggregation

Parallelizing requests significantly reduces evaluation time for large datasets, especially when each line requires a separate LLM call.

---

## **5. Document-Level Aggregation**

After all lines are processed, the system computes:

* **average fluency score** across all lines
* **average coherence score**
* **total number of mistakes**
* a combined **average score** representing overall quality

Formally:

[
\text{Fluency}*{avg} = \frac{1}{N} \sum*{i=1}^{N} f_i
]

[
\text{Coherence}*{avg} = \frac{1}{N} \sum*{i=1}^{N} c_i
]

[
\text{Final Score} = \frac{\text{Fluency}*{avg} + \text{Coherence}*{avg}}{2}
]

where ( f_i ) and ( c_i ) are the line-level scores produced by the LLM.

This produces a stable summary metric even when individual lines vary in complexity.

---

## **6. Error Handling and Robustness**

The script is designed to remain stable under imperfect conditions:

* Missing API keys raise explicit user-facing errors.
* Lines producing invalid JSON return a structured error object with zeros as fallback scores.
* The pipeline continues processing even if individual LLM calls fail.

This robustness is essential in large-batch evaluations where occasional API issues or inconsistent model outputs may occur.

---

## **7. I/O Structure and Experiment Integration**

The module includes:

* a command-line interface for batch processing
* optional verbose output with detailed mistake breakdowns
* optional JSON file export of evaluation results
* compatibility with both single-line and multi-line files

These features allow seamless integration into larger experimental frameworks, including benchmarking pipelines, quality-control validation, or iterative text-generation loops.

---

## **8. Research Applications**

This component is applicable to research tasks requiring human-like linguistic evaluation, such as:

* assessing narrative generation quality
* comparing models on fluency and coherence
* analyzing student writing or L2 learning outputs
* validating datasets for grammatical correctness
* serving as a soft-evaluation metric for story or sentence generation tasks

The combination of structured numerical scoring and explicit error detection makes it suitable for both quantitative and qualitative research methodologies.
