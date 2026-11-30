# Shannon entropy
H(X) = -Σ p_i log₂(p_i), with 0 log₂ 0 := 0.

For two outcomes: h(p) = -p log₂ p -(1-p) log₂(1-p).
Domain p ∈ [0,1]; range [0,1] bits. Symmetry h(p)=h(1-p); maximum at p=0.5; zero at endpoints. For n outcomes, maximum log₂(n).

Reject nonfinite, negative, out-of-range or invalid probability distributions. Never silently reinterpret arbitrary scores as probabilities. Numerical tolerance must be explicit and tested.

Illustrative binary lab labels: high if H>0.8, moderate if H>0.35 and H≤0.8, low otherwise. These are educational thresholds, not experimentally established model decision thresholds.
