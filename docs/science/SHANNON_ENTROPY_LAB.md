# Shannon Entropy Lab — approved UX
Approved by the project owner on 30 November 2026. Preserve the exact interaction and visual hierarchy demonstrated in conversation. This specification is not a claim that React is running.

## Layout and behavior
- Title: Shannon Entropy Lab.
- Caption: Dos hipótesis posibles de interpretación.
- Display H(X)=-Σ p_i log₂(p_i).
- Two-column result: Entropía (four decimals, bits) and Incertidumbre (Alta, Moderada, Baja).
- Initial probability A=50%; slider 0–100, step 1; B=100-A.
- Graph SVG viewBox 0 0 340 205; chart x=38..325, baseline y=170, height=150. Horizontal grid at 0,.25,.5,.75,1. X labels 0%,25%,50%,75%,100%. Axis caption: Probabilidad de la hipótesis A.
- Curve cyan #22b8cf, width 3; 101 equally spaced samples. Vertical marker violet #a78bfa dashed 4 4; moving circle radius 6. Marker x=38+287p; y=170-150h(p).
- Below graph: Probabilidad A and current percentage, keyboard-accessible slider, rounded 14px distribution bar (cyan A, violet B), numeric labels for both.
- Contextual text updates immediately, no model or API required.
- At 50%: “Ambas hipótesis son igualmente probables. La incertidumbre es máxima.”
- At 0% or 100%: “La distribución concentra toda la probabilidad en una hipótesis. La entropía es cero.”
- Otherwise: “La distribución de probabilidades es desigual. La incertidumbre disminuye a medida que una hipótesis domina.”
- Footer: “Demostración matemática, no una medición real del modelo. Los umbrales son ilustrativos y deberán calibrarse experimentalmente.”
- Labels: H>0.8 Alta; H>0.35 Moderada; otherwise Baja.
- Theme-responsive neutral surface, cyan/violet accents; preserve readability and accessibility.

## Acceptance
SEL-001 exact approved hierarchy; SEL-002 formula; SEL-003 slider; SEL-004 instant entropy; SEL-005 moving curve marker; SEL-006 distribution; SEL-007 contextual explanation; SEL-008 offline; SEL-009 distinguish uncertainty from accuracy; SEL-010 reproducible mathematical tests.

## Component map
ShannonEntropyLab.tsx orchestrates EntropyChart, ProbabilitySlider, DistributionBar, EntropyFormula, EntropyResult and EntropyExplanation. useEntropy.ts handles state; utils/entropy.ts pure math; types.ts defines contracts; tests/entropy.test.ts covers calculations and UI behavior when tooling is available. All paths under frontend/src/features/entropy_lab/.
