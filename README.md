# SaaS Data-Use Assessment

A reusable toolkit for assessing whether a SaaS vendor trains on, fine-tunes on, or otherwise derives value from your data, and for holding them to that contractually.

This repo exists because the common vendor promise, "we don't train on your data," is often narrower than it sounds. It can be accurate while leaving the door open to fine-tuning, synthetic data generation, embeddings, aggregation, and analytics built from your data. This toolkit helps you find and close those gaps before you sign.

## What this is

A governance and procurement toolkit. It contains:

- A vendor questionnaire you send to every SaaS vendor.
- A DPA (Data Processing Agreement) clause library with sample language and the specific gap each clause closes.
- A scoring rubric and a reusable scorecard for comparing vendors side by side.
- A red-flags guide covering common failure modes, including a meta-flag for vagueness.
- A glossary that separates terms vendors often blur together.

## What this is NOT

This is not software that verifies a vendor's behavior. As an end client, you usually cannot independently prove what a vendor does inside its own infrastructure after your data is processed. You can review evidence, attestations, tenant settings, and contractual controls, but those do not give you the same certainty as direct technical control. There is no code you can run against a vendor's infrastructure to prove what they do internally.

That is structural, not a gap in this toolkit. Your strongest leverage is contractual and procedural: what you ask before you buy, and what you require in the contract. This toolkit is built around that reality.

This is also not legal advice. The clause library gives you language to take to a lawyer. It is not language to sign without review.

## The core problem in one paragraph

"Training" is often used narrowly to mean updating a base model's weights. A "no training" clause may be ambiguous if it does not define whether it also covers fine-tuning, continued training, model improvement, synthetic data generation, embeddings and other derived artifacts, or aggregation. Fine-tuning is itself a form of training, but vendors may treat these activities separately in their terms, so each should be named explicitly rather than assumed to be covered. Many SaaS AI features also rely on a third-party foundation model provider, so the vendor's own "no training" claim may be true of the vendor while the real question, what the upstream provider does, goes unanswered. This toolkit targets both gaps.

## How to use it

1. Read `glossary.md` so you can tell the relevant terms apart.
2. Send `vendor-questionnaire.md` to the vendor.
3. Use `dpa-clause-library.md` to negotiate the contract.
4. Score the vendor with `scoring-rubric.md` and record it in `vendor-scorecard.csv`.
5. Check the result against `red-flags.md` before deciding.

## Contributing

This is meant to be a community-maintained resource. Good contributions are new red flags, clearer clauses, questionnaire items, and corrections, all grounded in real practice. See `CONTRIBUTING.md` for how, `CODE_OF_CONDUCT.md` for the ground rules, and `PULL_REQUEST_TEMPLATE.md` for pull request guidance.

## Status and disclaimer

This is a starting framework, maintained as an open resource. It reflects how SaaS data-use and AI training commitments are commonly structured, not the specifics of any one vendor or jurisdiction. Always involve qualified legal counsel before relying on contract language.

## License

MIT. See `LICENSE`.
