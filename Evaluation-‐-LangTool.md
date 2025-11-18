## **1. Grammar Evaluation Module (Description)**

This module performs grammar quality assessment for Romanian text using LanguageTool, a rule-based grammar-checking system.

---

## **2. Input Processing**

The module accepts raw text segments and performs minimal preprocessing:

* Texts are passed directly to LanguageTool without normalization.
* Word count is estimated using whitespace tokenization.
  This approximation is sufficient for error-rate estimation and introduces negligible distortion in short or medium-length samples.

For each segment, the number of words (W) is computed as the length of the token list returned by `text.split()`.

---

## **3. Grammar Error Detection**

Grammar checking is performed using the `language_tool_python` interface, which exposes LanguageTool’s rule-based detection mechanism.
For Romanian (“ro-RO”), LanguageTool includes rules targeting:

* spelling and orthographic errors
* morphological agreement
* verb conjugation consistency
* punctuation and spacing errors
* common stylistic violations

Each detected issue is returned as a *match* object.
For a given text, the total number of matches is treated as the number of grammar errors (M).

---

## **4. Scoring Metric**

The grammatical quality score is defined as an error-rate–based metric:

[
S = 1 - \frac{M}{W}
]

where:

* (W) = total number of words
* (M) = number of detected grammar errors

This formulation treats grammar quality as the proportion of words without associated errors.
The score is clamped to the interval ([0, 1]) to handle cases with high error density.

Interpretation:

* (S \approx 1): grammatically clean text
* (S \approx 0): high density of rule violations
* (S = 1) for empty input (no evaluable content)

This metric is intentionally simple to maintain transparency and interpretability when used alongside more complex neural evaluation metrics.

---

## **5. Implementation Notes**

* The module is implemented in Python and uses `argparse` to provide command-line configurability.
* Grammar checking is executed independently for each text passage, enabling batch evaluation.
* Since LanguageTool is rule-based, results are deterministic and suitable for reproducible experiments.
* No model training or fine-tuning is required, allowing the metric to run efficiently on standard hardware.

---

## **6. Use Cases in Research Contexts**

This component can be inserted into various stages of an NLP research workflow, such as:

* assessing grammatical accuracy of machine-generated text
* evaluating LLM outputs in controlled experiments
* constructing multi-dimensional quality profiles combining coherence, fluency, and correctness
* benchmarking generation models with transparent, interpretable metrics

