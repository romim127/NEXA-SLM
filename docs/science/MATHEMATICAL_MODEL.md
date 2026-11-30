# Mathematical model and module contracts
Design only; not implemented.
| Module | Proposed contract |
|---|---|
| entropy.py | Validated categorical distribution → Shannon entropy in bits; binary entropy helper |
| probability.py | Validate finite probabilities, domain and sum within documented tolerance |
| distributions.py | Typed hypothesis identifiers, masses, provenance, unknown/other; reject duplicates |
| uncertainty.py | Entropy and optional normalized entropy, support size and interpretation limitations |
| normalization.py | Explicit conversion of eligible scores (e.g. softmax of logits); never claim calibration |
| calibration.py | Held-out reliability assessment, Brier score, log loss and ECE with documented bins; fitting separated from evaluation |
| intent_entropy.py | Validated hypotheses + provenance → experimental uncertainty report; no automatic production decision |

H(p)=-Σ p_i log₂ p_i. Normalized entropy H/log₂(n) for n>1; n=1 handled explicitly as 0; empty support invalid. Record n, model version, probability provenance and calibration status. Unavailable or invalid distributions produce an explicit error/unavailable state, not zero.

Lab frontend computes binary entropy locally in TypeScript with the same convention. Cross-language reference fixtures required. Thresholds of the pedagogical display must never be reused as production decision gates without explicit evidence and approval.
