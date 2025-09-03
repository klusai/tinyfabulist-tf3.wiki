# 📊 Analiza datasetului **ds-tf2-en-ro-3m** (split „test”)

### 🔑 Date cheie (medie / fabulă)

* **Fable (EN):** 1,513 caractere / 310 tokens → **4.9 char/token**
* **Traducere (RO):** 1,592 caractere / 574 tokens → **2.8 char/token**
* **Total corpus:** 98M tokens (38M EN + 60M RO) — raportat la **110k entries**

---

## 📌 Constatare

Deși româna are doar **+9% caractere** față de engleză, necesită **+85% tokens**.
👉 Aproape **jumătate (40–50%) din context window se pierde** din cauza redundanței morfologice.

---

## ❗ De ce e rău că pierdem aproape jumătate din context în română

### 🧾 Mai puțină informație pe aceeași fereastră

* LLM cu **128k tokens**:

  * Engleză → \~627k caractere
  * Română → \~358k caractere
* ➝ **43% mai puțin conținut vizibil** la același cost.

### 🧠 Context redus → performanță mai slabă

* În sarcini precum **traducere, rezumate, QA**, modelul „uită” începutul mai repede.

### 💸 Costuri de inferență mai mari

* Aceeași propoziție în română consumă aproape **dublu tokens**.
* Fiecare token = cost suplimentar (compute + memorie).

### ⚖️ Inechitate între limbi

* Modelele pre-antrenate pe engleză devin **sub-eficiente pentru română**.
* Utilizatorul român plătește mai mult și primește mai puțină informație pe fereastră.

---

## ✅ Concluzie

Un **LLM construit de la zero**, cu vocabular adaptat **EN–RO**, ar:

* 📉 **Reduce raportul token/char**
* 📈 **Valorifica mai eficient contextul**
* 🗣️ **Produce rezultate mai naturale pentru română**
