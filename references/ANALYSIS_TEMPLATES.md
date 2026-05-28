# Analysis Templates

Eight reusable templates covering the most common AB experiment analysis scenarios.

---

## Template 1: Full 8-Dimension Analysis

**Goal**: Comprehensive post-experiment evaluation covering all critical angles.

| # | Dimension | Core Question | Key Metrics |
|---|-----------|---------------|-------------|
| 1 | Top-line metrics | Overall impact? | Revenue, orders, conversion rate, AOV |
| 2 | Penetration | Did users engage? | Feature reach rate, usage rate |
| 3 | Funnel analysis | Where did lift/drop occur? | Impression→click→cart→purchase |
| 4 | Traffic shift | Any cannibalization? | Per-channel UV/revenue share |
| 5 | Segment analysis | Who benefited most? | Per-segment revenue and conversion |
| 6 | Retention | Long-term impact? | D1/D7/D30 retention rates |
| 7 | Bounce rate | Experience degradation? | Page-level bounce rates |
| 8 | Data quality | Can we trust results? | Event volumes, completeness |

**Output**: Summary table with all dimensions, significance markers, attribution paragraph, and recommendation.

---

## Template 2: Three-Layer Drill-Down

**Goal**: Locate exact source of lift/loss from platform → page → component.

```
Platform Revenue: +2.3% (p=0.02)
├── Homepage: +3.8% (p=0.01) ← primary
│   ├── Recommendations: +6.2% (p=0.005) ← root
│   ├── Search bar: -0.5% (ns)
│   └── Navigation: +0.3% (ns)
├── Search page: +0.5% (ns)
└── Product page: +1.1% (ns)
```

Cross-validate: sum of parts ≈ total. Flag any missing leakage.

---

## Template 3: Pre-Experiment Baseline

**Goal**: Quantify current state before launching.

| Step | Action | Output |
|------|--------|--------|
| Scale | Count UV, revenue, orders + share of total | Scale overview |
| Baseline | Compute conversion, AOV, frequency | Baseline card |
| Segments | Compare across segments | Segment matrix |
| Impact | UV × value × lift × annualization | Expected range |

Output: One-page report with conservative/moderate/optimistic projections.

---

## Template 4: Negative Result Diagnosis

**Goal**: Systematically locate source of negative result.

Six steps:
1. Data quality check (randomization, contamination, events)
2. User segment split (all negative or specific?)
3. Component split (which modules lost?)
4. New vs returning (novelty or adaptation?)
5. Traffic shift (zero-sum between channels?)
6. External factors (promos, outages, competitors?)

Output: Root cause + source coordinates + recoverable? + recommendation.

---

## Template 5: Hypothesis-Verification Matrix

**Goal**: Validate multiple attribution hypotheses with cross-dimensional evidence.

| Hypothesis | Segments | Time | Markets | Categories | Behavior | Verdict |
|------------|----------|------|---------|------------|----------|---------|
| H1: New users | + | + | ? | - | + | Best fit |
| H2: Price | - | + | + | + | - | Partial |
| H3: Seasonal | - | - | + | ? | - | Rejected |

Select hypothesis with highest support ratio. Plan validation query.

---

## Template 6: Pareto Optimization

**Goal**: Find optimal variant when metrics trade off.

| Variant | Revenue | Bounce Δ | Frontier? |
|---------|---------|----------|-----------|
| Aggressive | +5.2% | +3.1% | No |
| Moderate | +3.8% | +0.5% | Yes |
| Hybrid | +4.5% | +1.8% | Yes |

Apply constraint (e.g., bounce ≤ +2%), select best within constraint.

---

## Template 7: Non-Inferiority Test

**Goal**: When experiment ties, determine if safe to ship.

1. Confirm tie (p > 0.05)
2. Set margin δ (max acceptable degradation, e.g., -1%)
3. Compute 95% CI of effect
4. CI lower bound > -δ → PASS → safe to ship

Include secondary factors table (cost, performance, complexity).

---

## Template 8: Seasonal Effect Comparison

**Goal**: Compare performance across normal vs. promotional periods.

| Period | Effect | Significance |
|--------|--------|--------------|
| Normal (14d) | +2.8% | p=0.02* |
| Ramp-up (3d) | +3.5% | p=0.08 |
| Peak (2d) | +0.8% | p=0.52 |
| Cool-down (5d) | +2.1% | p=0.11 |

Burst coefficient = peak / normal = 0.29
Use for promo-period forecasting: normal_effect × burst_coefficient.

---

## Usage Guide

| Scenario | Template |
|----------|----------|
| Full evaluation | 1 |
| Locate source | 2 |
| Plan new experiment | 3 |
| Negative result | 4 |
| Multiple hypotheses | 5 |
| Pick best variant | 6 |
| Tie → ship decision | 7 |
| Promo vs normal | 8 |

**Combinations**: Standard (1+2), Diagnosis (4+5), Decision (6 or 7), Full lifecycle (3→1→2→5/6/7)
