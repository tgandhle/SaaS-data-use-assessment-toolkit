# DPA Clause Library

Sample contract language for closing the gaps a plain "no training" clause leaves open. Each clause states the gap it closes and gives example wording.

**This is not legal advice.** Use this as a starting point to discuss with qualified counsel. Wording must be adapted to your jurisdiction, your vendor relationship, and the rest of the agreement. Sample language here is illustrative, not a finished contract.

Clauses are grouped into Required (the core protections) and Recommended (stronger protections worth pursuing).

**A note on "Customer Data":** Every clause below turns on how "Customer Data" is defined. Define it broadly and check the vendor's own definition first. See `glossary.md` for a recommended broad definition covering prompts, files, outputs, metadata, logs, telemetry, embeddings, support content, and derived data. A narrow vendor definition quietly removes data from the scope of every protection here.

---

## Required clauses

### R1. Comprehensive use restriction
**Gap it closes:** A "no training" clause may be read to forbid only base-model weight updates. It can leave fine-tuning, derivation, synthetic data, and embeddings open unless they are named.

> Vendor shall not use Customer Data to train, fine-tune, continue training of, develop, or improve any machine learning or AI model, nor to derive, generate, or create any synthetic, aggregated, anonymized, or de-identified dataset, nor to create embeddings, vector representations, indexes, or other derived artifacts, except solely as necessary to provide the contracted Services to Customer.

The "except solely as necessary to provide the Services" limit is important. It permits normal operation (including inference and any embeddings strictly required to deliver the Service) while forbidding secondary use.

### R2. No broad anonymization carve-out
**Gap it closes:** A carve-out for "anonymized" or "aggregated" data can reopen everything R1 closed.

> Vendor shall not rely on anonymization, aggregation, or de-identification of Customer Data as a basis for any use not expressly permitted under this Agreement. No use of derived or de-identified data for product or model improvement is permitted without Customer's prior written consent.

If the vendor insists on some carve-out, require it to be narrowly scoped and named, not open-ended.

### R3. Subprocessor flow-down
**Gap it closes:** Your contract binds only the vendor. Subprocessors, including the foundation model provider, may otherwise be unbound.

> Vendor shall impose data protection and use-restriction obligations on each subprocessor that are no less protective than those in this Agreement, including all restrictions in clause R1. Vendor shall maintain and make available a current list of all subprocessors and provide notice before adding any new subprocessor.

### R4. Retention and deletion
**Gap it closes:** Non-training does not mean non-retention. Inputs and outputs may be logged, and copies may persist in backups, support systems, and subprocessor environments after a deletion request.

> Vendor shall retain Customer Data only as long as necessary to provide the Services, and shall delete Customer Data within [X] days of Customer's request or of termination of the Agreement. Deletion shall extend to production systems, logs, backups and disaster-recovery copies, support and observability systems, abuse-review queues, derived artifacts including embeddings and vector representations, and copies held by subprocessors, subject only to documented backup retention schedules and legal-hold obligations, which Vendor shall disclose. Vendor shall certify deletion in writing on request.

### R5. Audit and evidence rights
**Gap it closes:** Without evidence rights, you rely entirely on the vendor's word.

> Vendor shall, on reasonable request, provide independent assurance evidence, which may include a SOC 2 Type 2 report, ISO 27001 certification, or an equivalent third-party attestation, together with evidence that controls excluding Customer Data from unauthorized training, model improvement, derivation, and retention were tested and operating effectively during the relevant period. Where Vendor relies on a third-party model provider, Vendor shall provide that provider's relevant attestation.

SOC 2 Type 2 is one acceptable form of evidence, not the only one. What matters is that the relevant control is independently tested, however the assurance is structured.

---

## Recommended clauses

### O1. Explicit human-review disclosure
**Gap it closes:** Human review for abuse or safety monitoring is a common carve-out, separate from training.

> Vendor shall disclose all circumstances under which Customer Data is accessed or reviewed by humans, and shall limit such access to the minimum necessary for the disclosed purpose.

### O2. Breach notification
**Gap it closes:** Delayed notice limits your ability to respond.

> Vendor shall notify Customer without undue delay, and no later than [X] hours, after becoming aware of any security incident affecting Customer Data.

### O3. Geographic processing limits
**Gap it closes:** Uncontrolled data location creates jurisdictional and regulatory exposure.

> Vendor shall process and store Customer Data only within [agreed regions], and shall not transfer Customer Data outside those regions without Customer's prior written consent.

### O4. Change-of-terms protection
**Gap it closes:** A vendor can weaken data-use terms at renewal or via a unilateral update.

> No change to Vendor's data-use practices or to this Agreement's data protection terms shall apply to Customer Data without Customer's prior written agreement.

### O5. Embeddings and derived artifacts
**Gap it closes:** Embeddings can preserve semantic information from your data and may be retained or reused separately from the raw data, including after the raw data is deleted.

> Vendor shall not use embeddings, vector representations, indexes, or other artifacts derived from Customer Data for any purpose other than providing the contracted Services to Customer, and shall delete such artifacts when the underlying Customer Data is deleted, subject to the same retention and deletion terms that apply to Customer Data.

---

## How to prioritize

If you can only negotiate a few points, prioritize R1 (comprehensive use restriction) and R2 (no broad carve-out). Those two close the largest exploitable gaps. R3 (flow-down) matters most when the vendor relies on a third-party model, which is common.
