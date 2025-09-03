# 📊 Analysis of the **ds-tf2-en-ro-3m** dataset (split “test”)

### 🔑 Key data (average / fable)

* **Fable (EN):** 1,513 characters / 310 tokens → **4.9 char/token**
* **Translation (RO):** 1,592 characters / 574 tokens → **2.8 char/token**
* **Total corpus:** 98M tokens (38M EN + 60M RO) — across **110k entries**

---

## 📌 Finding

Although Romanian has only **+9% more characters** than English, it requires **+85% more tokens**.
👉 Almost **half (40–50%) of the context window is lost** due to morphological redundancy.

---

## ❗ Why it’s bad that almost half the context is lost in Romanian

### 🧾 Less information in the same window

* LLM with **128k tokens**:

  * English → \~627k characters
  * Romanian → \~358k characters
* ➝ **43% less visible content** at the same cost.

### 🧠 Reduced context → weaker performance

* In tasks like **translation, summarization, QA**, the model “forgets” the beginning faster.

### 💸 Higher inference costs

* The same sentence in Romanian consumes almost **double the tokens**.
* Each token = extra cost (compute + memory).

### ⚖️ Inequality between languages

* Models pre-trained on English are **sub-efficient for Romanian**.
* Romanian users pay more and get less information per window.

---

## ✅ Conclusion

An **LLM built from scratch**, with a vocabulary adapted to **EN–RO**, would:

* 📉 **Reduce the token/char ratio**
* 📈 **Make better use of context**
* 🗣️ **Produce more natural results for Romanian**
