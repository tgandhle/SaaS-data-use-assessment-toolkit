# Red Flags

The four failure modes below are recurring sources of data-use risk in SaaS AI reviews. They show up across many vendors, which is why a generic toolkit is useful. Learning to spot them covers a meaningful part of the problem.

---

## 1. Blanket "no training" that ignores derivation

**What it looks like:** The vendor says "we do not train on your data" and stops there. No mention of fine-tuning, synthetic data, or aggregation.

**Why it is a problem:** "Training" is one narrow operation. The statement may still leave ambiguity if the contract does not define whether "training" includes fine-tuning, continued training, derivation, synthetic data generation, or aggregation. So a vendor can do those things while a narrow "no training" promise stays technically accurate. The promise answers a question you did not ask.

**How to spot it:** Ask question 3 from the questionnaire. If the answer to "do you also restrict derivation and synthetic data" is a repeat of "we don't train," the gap is open.

**Closes with:** Clause R1.

---

## 2. The buried anonymization carve-out

**What it looks like:** A clause like "we will not use your data, except aggregated or anonymized data for product improvement." Often deep in the DPA or terms.

**Why it is a problem:** The carve-out reopens what the main restriction closed. And "anonymized" is not a guarantee of safety; re-identification and leakage are documented risks. A vendor can extract real value through this exception while appearing restrictive.

**How to spot it:** Search the DPA and terms for "aggregated," "anonymized," "de-identified," and "improve." Read what follows each.

**Closes with:** Clause R2.

---

## 3. Subprocessor terms that do not flow down

**What it looks like:** The vendor makes strong promises about its own behavior but is quiet about the third parties it sends data to, including the foundation model provider.

**Why it is a problem:** Your contract binds only the vendor. If restrictions do not flow down, a subprocessor can do what the vendor promised not to. Since many SaaS AI features rely on a third-party model, this is often where the actual data use happens.

**How to spot it:** Ask for the subprocessor list (question 7). Check whether the contract requires subprocessors to accept the same restrictions.

**Closes with:** Clause R3.

---

## 4. Consumer-tier model under an enterprise-looking product

**What it looks like:** A polished, enterprise-marketed SaaS product that is built on a consumer or default tier of a foundation model, where training is on by default unless disabled.

**Why it is a problem:** The vendor may have done nothing wrong themselves, but if they wired up the wrong tier or left a default opt-in setting, your data can flow into training upstream regardless of the vendor's own intentions.

**How to spot it:** Ask which provider and tier (questions 1 and 2). Default data-use settings can differ by provider and tier, so confirm the specifics rather than assuming. Vagueness here is itself the flag.

**Closes with:** Selecting a vendor on a credible enterprise tier, plus clause R3 flow-down.

---

## The meta-flag: vagueness

Across all four, the common signal is a vendor who answers a specific question with a general reassurance. "We take privacy seriously" is not an answer to "do you generate synthetic data from our inputs." Treat a non-answer as a yellow at best.
