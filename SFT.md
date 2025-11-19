# **Core Idea**

The model receives *instruction → correct response* pairs, and its task is to learn how to reproduce the desired answer whenever it sees the instruction.
It is similar to *showing the model many demonstrations* until it generalizes the style and behavior.

---

# **Abstract Mechanism (4 Steps)**

## **1. The model already has general knowledge**

Pre-training has taught it:

* grammar,
* vocabulary,
* semantic relationships,
* narrative structures,
* coherence,

but it **does not know** how you want it to answer in a specific format (e.g., children’s fables, LLaMA-style instructions, structured outputs, etc.).

SFT starts from this general foundation.

---

## **2. The SFT dataset provides “behavior examples”**

Every entry shows:

**How the model should react** to a given user request.

Abstract example:

```
Input:    Instruction
Output:   Correct response (desired style)
```

The model is forced to predict the exact full text of the answer.

---

## **3. The model is trained to predict every token of the response**

In practice:

* The **prompt + correct answer** are concatenated into a single sequence.
* The model is trained to predict the next token at every step.
* Labels are identical to the input (`labels = input_ids`), using teacher forcing.

The model does not try to “decide” on its own—
it **learns by imitating perfect demonstrations**.

---

## **4. The model adjusts its probability distributions**

During training:

* It increases the probability of tokens that appear in correct answers.
* It decreases the probability of tokens that would be “wrong.”
* It learns stylistic patterns such as:

  * structure,
  * tone,
  * vocabulary,
  * length,
  * formatting.

After enough examples, the model internalizes the pattern without needing explicit demonstrations.

---

# **What the model gains after SFT**

* It does not become “more intelligent” in a general sense,
* but it becomes **better aligned**:

  * responds more predictably,
  * follows the desired format,
  * uses the expected style,
  * produces coherent results for the target task.

SFT is essentially how you tell the model:

> “When I ask you this, you answer like this.”

And you make it practice until those behaviors imprint into its probability 