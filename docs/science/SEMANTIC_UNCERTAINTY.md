# Semantic uncertainty
Proposed research: enumerate distinct intent hypotheses for the developer's input, including unknown/other when appropriate. Distinguish lexical, contextual, parameter, scope and implementation ambiguity. Hypotheses must be mutually exclusive for a single categorical distribution; composite intents may require separate distributions or another model.

Example: “Quiero centrar una función”: visual alignment, mathematical meaning, code organization, unknown. Probabilities 0.50, 0.20, 0.15, 0.15 are invented for demonstration only, not inferred measurements.

Low entropy is not correctness. Missing hypotheses, model miscalibration, out-of-domain inputs and overconfidence can invalidate an apparent certainty. Abstention, clarification and deterministic registry verification remain mandatory. No raw token entropy should be advertised as semantic entropy.
