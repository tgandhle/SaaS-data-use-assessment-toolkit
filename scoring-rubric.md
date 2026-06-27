# Scoring Rubric

Score each vendor against these criteria and record the result in `vendor-scorecard.csv`. The rubric maps to the questionnaire and the clause library, so a low score points directly to which clause to negotiate.

Each dimension is scored Green, Yellow, or Red. The overall rating is driven by the worst dimensions, not the average. A single Red on a core dimension should hold up the decision regardless of how green the rest looks.

---

## Dimension 1: Model ownership and tier
- **Green:** Vendor runs its own model, or uses a named enterprise/commercial tier of a foundation model provider that disables training by default.
- **Yellow:** Uses a third-party provider but is vague about the tier, or uses a tier where training default is unclear.
- **Red:** Uses a consumer tier, an unknown provider, or will not disclose.

## Dimension 2: Scope of use restriction
- **Green:** Contract restricts training, fine-tuning, derivation, and synthetic data generation explicitly.
- **Yellow:** Restricts training and fine-tuning but is silent on derivation or synthetic data.
- **Red:** Only a blanket "no training" statement, or nothing in the contract at all.

## Dimension 3: Anonymization / aggregation carve-out
- **Green:** No carve-out, or a narrowly scoped one you have reviewed and accepted.
- **Yellow:** A carve-out exists, is disclosed, but is broadly worded.
- **Red:** A broad carve-out for "anonymized" or "aggregated" data used for product or model improvement, or the vendor relies on this without clear disclosure.

## Dimension 4: Subprocessor transparency and flow-down
- **Green:** Full subprocessor list provided, restrictions flow down explicitly.
- **Yellow:** List available but flow-down unclear or partial.
- **Red:** No subprocessor list, or no flow-down of restrictions.

## Dimension 5: Retention and deletion
- **Green:** Clear retention window, deletion on request, covers logs, backups, support systems, and derived data including embeddings.
- **Yellow:** Retention stated but vague, or deletion rights limited or silent on backups and derived artifacts.
- **Red:** No stated retention limit, or no deletion rights.

## Dimension 6: Embeddings and derived artifacts
- **Green:** Embeddings and derived artifacts are restricted to service delivery and deleted with the underlying data.
- **Yellow:** Embeddings created but their reuse, retention, or deletion is unclear.
- **Red:** Embeddings or derived artifacts reused beyond service delivery, or retained after data deletion, or vendor will not answer.

## Dimension 7: Human review
- **Green:** Human review disclosed and limited, or none occurs.
- **Yellow:** Human review occurs, disclosed but broadly scoped.
- **Red:** Undisclosed, or refuses to answer.

## Dimension 8: Audit and attestation
- **Green:** Independent assurance provided (SOC 2 Type 2, ISO 27001, or equivalent third-party attestation) with evidence covering exclusion of data from training, model improvement, and derivation pipelines; upstream provider attestation available where relevant.
- **Yellow:** Independent assurance provided but the relevant control is not clearly in scope.
- **Red:** No independent attestation available.

---

## Overall rating

- **Proceed:** All core dimensions (2, 3, 4) are Green, no dimension is Red.
- **Proceed with negotiation:** Any Yellow on a core dimension. Use the clause library to close it before signing.
- **Hold:** Any Red on a core dimension (2, 3, or 4), or two or more Reds overall. Do not sign until resolved.

The core dimensions are weighted because they are where "no training" often fails: scope of restriction, the carve-out, and flow-down.
