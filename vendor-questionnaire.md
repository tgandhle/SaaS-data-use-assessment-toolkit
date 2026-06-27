# Vendor Questionnaire

Send these to every SaaS vendor whose product touches your data. The questions are ordered so the early answers tell you which later answers matter most. Record responses in `vendor-scorecard.csv`.

For each question: what you are really trying to learn is noted underneath. Do not skip that part. The point is not to collect answers, it is to find the gap.

---

### 1. Do you run your own model, or do you use a third-party foundation model provider?
*Establishes whether the vendor can even train, and where the real risk sits. Many SaaS AI features rely on a third-party model. If so, the vendor's own "no training" claim may be true of the vendor while the real question is about the provider.*

### 2. If you use a third-party provider, which one, and which tier or plan?
*Default data-use settings can differ by provider and tier. Some commercial and enterprise tiers disable training by default while some consumer tiers do not, but this varies, so confirm the specific provider, tier, and contractual terms rather than assuming. An enterprise-looking product can sit on a consumer-tier model underneath.*

### 3. Does your contract restrict only "training," or also fine-tuning, deriving, and generating synthetic or aggregated data from our data?
*This is the central question. "No training" alone leaves fine-tuning and derivation open. You want all of it named explicitly.*

### 4. Is there any carve-out permitting use of "anonymized," "aggregated," or "de-identified" data for product or model improvement?
*A common hidden gap. A carve-out here can reopen everything the main restriction closed. If one exists, you need its exact wording and scope.*

### 5. Do you generate synthetic data from customer data for any purpose?
*Directly targets the synthetic-data side door. Silence in a contract usually favors the vendor, so ask explicitly.*

### 6. Do you create, store, reuse, or share embeddings, vector representations, indexes, or retrieval artifacts derived from our data? If so, for what purpose, for how long, and are they deleted when our data is deleted?
*Embeddings can preserve semantic information from your content and may be retained or reused separately from raw data. A vendor can delete your raw data while keeping embeddings derived from it. This question closes that gap, which matters most for RAG and AI-search products.*

### 7. Will you provide your full subprocessor list, and do all data-use restrictions flow down to them?
*Your contract binds only the vendor. Without flow-down, a subprocessor, including the foundation model provider, may not be bound by the same restrictions.*

### 8. What is your data retention period, including logs, backups, and derived data, and can we request deletion?
*Non-training does not mean non-retention. Inputs may be logged for "abuse monitoring" or "safety review" even when training is excluded, and copies may persist in backups and support systems. You want the retention window and deletion rights in writing, covering more than just the production database.*

### 9. Do humans review our data for any purpose (such as abuse or safety monitoring)?
*A common carve-out even when training is excluded. Human review is a different exposure than training and is often overlooked.*

### 10. Can you provide independent assurance (such as a SOC 2 Type 2 report, ISO 27001 certification, or equivalent third-party attestation), and does it cover controls that exclude our data from training, model improvement, and derivation pipelines?
*Independent assurance audits only the controls the vendor put in scope. The report existing is not enough. You want evidence that the relevant control is present and tested, and SOC 2 is one acceptable form among several.*

### 11. Where is our data processed and stored geographically?
*Relevant for legal jurisdiction, regulatory compliance, and which laws govern any dispute.*

---

## How to read the answers

A confident, specific answer with documentation is a good sign. Vague answers, reluctance to share the subprocessor list, "no training" repeated in response to a derivation question, or a broad anonymization carve-out are all signals to slow down. Cross-check against `red-flags.md`.
