# Week 2 – Which Induction Has Maximal Impact on the Sneppen Parkinson Model?

**Course:** Physics of Molecular Diseases  
**Topic:** Protein Folding Diseases II — Protein Quality Control (PQC)  
**Subunit:** Deterministic model of protease dynamics in Parkinson's disease  
**Question:** *"Which of (i) proto-fibrils s, (ii) oligomers ααα, (iii) fibrils F have a maximal impact on model outcome?"*

---

## Short answer

**(i) s-induction has the maximal overall impact.**  
**(ii) ααα-induction is the most efficient per unit metabolic cost.**  
**(iii) F-induction is consistently the weakest across all metrics.**

The full answer requires four complementary analyses, because "maximal impact" depends on what outcome you optimise for.

---

## Why the answer is not obvious

All three inducers create negative feedback that competes with the core positive feedback loop of the Sneppen model (fibrils sequestering proteasomes). But they differ in:

- **Where** along the aggregation pathway they sense the stress
- **How fast** their signal responds to a drop in proteasome P
- **How strongly** they are coupled to P itself

The key insight is the distinction between:

| Question | Best inducer |
|----------|-------------|
| Which prevents disease onset at the lowest α? | (i) s |
| Which reduces disease severity most at equal α? | (i) s ≈ (ii) ααα |
| Which is most efficient per metabolic cost? | (ii) ααα |
| Which needs the least induction to suppress oscillations? | (i) s and (ii) ααα equally |

---

## The four analyses

### Analysis 1 — Threshold shift (disease prevention)

How much does each induction raise the disease threshold m_T?

| Model | m_T (oscillations onset) | Shift from base |
|-------|--------------------------|----------------|
| Base (σ = const) | ≈ 9 | — |
| (i) Induced by s | ≈ 25 | **+16** ← largest |
| (ii) Induced by ααα | ≈ 22 | +13 |
| (iii) Induced by F | ≈ 13 | +4 ← smallest |

s-induction raises m_T by nearly 3× the base value. This means a cell with s-induction can tolerate gene duplication of αSN (which doubles m) and still maintain homeostasis, whereas F-induction cannot.

### Analysis 2 — Disease severity at equal α (m = 25)

At α = 2.0 for all inducers:

| Model | P_mean | P_min | ⟨1/P⟩ | % time P < 0.5 | Oscillates? |
|-------|--------|-------|--------|----------------|------------|
| Base | 2.00 | 0.13 | 2.80 | 58.4% | YES ★ |
| (i) s | 2.23 | 1.87 | 0.45 | 0.0% | YES ★ |
| (ii) ααα | 1.97 | 1.86 | 0.51 | 0.0% | YES ★ |
| (iii) F | 1.14 | 0.46 | 1.51 | 31.5% | YES ★ |

Both s and ααα eliminate the dangerous low-P episodes entirely (P never drops below 1.87). F still allows P to drop below 0.5 for 31.5% of the time — nearly half as bad as the base model.

### Analysis 3 — Efficiency per metabolic cost

Proteasome upregulation is metabolically expensive (requires ATP, ribosomes, ubiquitin machinery). The efficiency metric asks: how much oligomer reduction per unit extra proteasome produced?

| Model | ⟨1/P⟩ | Extra σ cost | Reduction | Efficiency |
|-------|--------|-------------|-----------|------------|
| (i) s | 0.450 | +1.22 | 2.35 | 1.94 |
| (ii) ααα | 0.509 | +0.97 | 2.29 | **2.37** ← highest |
| (iii) F | 1.511 | +0.97 | 1.29 | 1.33 |

ααα-induction achieves almost the same oligomer reduction as s-induction (0.509 vs 0.450) but at **lower metabolic cost** (0.97 vs 1.22), making it the most efficient per unit energy spent.

### Analysis 4 — Minimum α to suppress oscillations

How much induction strength is needed to cross from oscillatory (disease) to steady state (health)?

| m | (i) s | (ii) ααα | (iii) F |
|---|-------|----------|---------|
| 20 | α ≈ 2.0 | α ≈ 1.5 | α ≈ 5.0 |
| 25 | α ≈ 2.5 | α ≈ 2.5 | α ≈ 7.0 |
| 30 | α ≈ 3.0 | α ≈ 4.0 | α ≈ 10.0 |

F requires 2–3× more induction strength to rescue the same disease state. Importantly, the gap widens as m increases (deeper into disease), meaning F-induction becomes progressively less useful for severe disease.

---

## The mechanistic explanation

### Why s has the highest impact

$$s = \frac{m}{1+P}$$

This is not just any signal — it is **algebraically and instantaneously anti-correlated with P**. When P drops, s rises at the same moment, with the same timescale. There is no delay. The feedback loop is:

```
P ↓  →  s = m/(1+P) ↑  →  σ_eff ↑  →  P ↑
```

The Pearson correlation between σ_eff and 1/P is highest for s-induction (Fig 2 in the code). This means s-induction is perfectly timed — it provides the most proteasome precisely when and where P is lowest.

### Why ααα is the most efficient

Oligomers ∝ 1/P, so σ_eff ∝ 1/(ε + P) also diverges as P → 0. This produces a very strong induction during the brief but dangerous P troughs (the "spikes" in the Sneppen oscillations). The result is a high rescue-per-unit-cost, even though the average σ_eff is lower than s-induction. The parameter ε prevents divergence, but also slightly limits the emergency response at extreme P depletion.

### Why F is the weakest

F is a **slow, time-integrated variable**. It accumulates as:

$$\frac{dF}{dt} = \frac{m}{1+P} - \gamma F P$$

F rises only after prolonged fibril production; it does not respond to instantaneous P drops. By the time F is high enough to significantly induce σ, the proteasome has already been sequestered into complexes C = [P:F]. The feedback signal arrives after the damage is done. This is a **delayed negative feedback**, which is well known in dynamical systems to be less stabilising — and can even generate oscillations itself rather than suppress them.

### The key structural difference

| Inducer | Signal form | Coupling to P | Feedback speed |
|---------|-------------|---------------|---------------|
| s | m/(1+P) | **Direct** (algebraic in P) | **Instantaneous** |
| ααα | 1/(ε+P) | **Direct** (algebraic in P) | Instantaneous, but bounded by ε |
| F | F(t) | **Indirect** (via ODE for F) | **Slow** (delayed by fibril kinetics) |

Both s and ααα create **true negative feedback on P** because their signals are direct functions of P. F creates feedback on F, which only indirectly and slowly propagates to P.

---

## Figures produced

| Figure | Description |
|--------|-------------|
| **Fig 1A** | Oligomers ⟨1/P⟩ vs m (log scale): all four models. Shows how far each induction shifts the onset curve to the right. |
| **Fig 1B** | Lewy body burden ∫F dt vs m: reduced by all inductions, F-induction least effective. |
| **Fig 1C** | Rescue curve at m = 25: ⟨1/P⟩ vs α for each inducer. Stars = still oscillating; circles = rescued to SS. |
| **Fig 1D** | Bar chart: % time with dangerous P < 0.5, with efficiency values overlaid. |
| **Fig 2** | Scatter plot σ_eff vs 1/P for each induction type (coloured by time). The Pearson ρ quantifies how well each inducer tracks the danger signal. |
| **Fig 3** | Normalised score bar chart across all five metrics: visual summary of the ranking. |

---

## How to run

**Requirements:** Python 3, NumPy, SciPy (solve_ivp, find_peaks, brentq), Matplotlib.  
**NumPy compatibility:** works on NumPy < 2.0 and ≥ 2.0.  

---

## Overall ranking

```
METRIC                        RANK         VALUES
──────────────────────────────────────────────────────────────────
Threshold shift (m_T)         s > ααα > F  25 > 22 > 13
Oligomer reduction (equal α)  s ≈ ααα >> F  0.45 ≈ 0.51 >> 1.51
Efficiency (per cost)         ααα > s > F  2.37 > 1.94 > 1.33
Min α to suppress osc.        s = ααα < F  2.5 = 2.5 << 7.0
Time spent safe (P > 0.5)     s = ααα >> F  100% = 100% >> 68.5%
──────────────────────────────────────────────────────────────────
OVERALL WINNER:   (i) s     — highest impact in 3 of 5 metrics
RUNNER-UP:        (ii) ααα  — most efficient per metabolic unit
WEAKEST:          (iii) F   — last in all 5 metrics
```

---

## Connection to biology and lecture material

| Concept | Implementation |
|---------|---------------|
| s = m/(1+P) from paper Appendix | Direct algebraic coupling in σ_eff for s-induction |
| ααα ∝ 1/P from paper eq. A.9–A.10 | σ_eff = σ₀ + α/(ε+P) for ααα-induction |
| Negative vs positive feedback | All 3 inductions are negative; F is weakest because it is not P-driven |
| Pearson ρ(σ_eff, 1/P) | Quantifies how well inducer tracks the danger signal (Fig 2) |
| Metabolic cost | Mean σ_eff − σ₀: ααα induces less on average but achieves similar outcome |
| Sneppen fig. 2: spiky P oscillations | P_min values show which induction prevents the dangerous troughs |
| Disease threshold m_T | Each induction shifts m_T differently; s provides the largest shift |

**Biological interpretation of the ranking:**

The finding that **s-induction is most impactful** implies that the most effective cellular stress response strategy is one triggered by the **earliest possible aggregate intermediate** — protofilaments — rather than waiting for mature fibrils or toxic oligomers. This is consistent with the known biology of Hsp70/Hsp40 chaperones, which recognise exposed hydrophobic patches on early misfolded species before they assemble into larger structures.

The finding that **ααα-induction is most efficient** suggests that if the metabolic cost of proteasome upregulation is a limiting factor (as it may be in aged neurons with reduced biosynthetic capacity), oligomer-sensing mechanisms provide the best return on investment.

The finding that **F-induction is weakest** is a cautionary note about relying on mature fibril formation as the trigger for therapeutic intervention — by the time fibrils are abundant, the proteasome population is already largely sequestered and the window for rescue may be narrow.

---

## References

- Sneppen, K., Lizana, L., Jensen, M.H., Pigolotti, S. & Otzen, D. (2009). *Modeling proteasome dynamics in Parkinson's disease.* **Physical Biology**, 6, 036005.
- Tiana, G., Krishna, S., Pigolotti, S., Jensen, M.H. & Sneppen, K. (2007). Oscillations and temporal signalling in cells. *Physical Biology*, 4, R1 — for theory of delayed vs instantaneous negative feedback.
- Lecture slides: *Physics of Molecular Diseases – Week 2, Protein Quality Control* (Prof. Ala Trusina, Niels Bohr Institute, 2020).
