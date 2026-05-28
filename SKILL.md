---
name: abt-experiment-analysis
description: AB experiment analysis skill covering the full experiment lifecycle — hypothesis formation, health monitoring, statistical evaluation, attribution, rollout decisions, and continuous optimization. Triggers on "AB test", "experiment analysis", "experiment results", "sample size", "rollout decision", or /abt-experiment-analysis.
argument-hint: "[--pre] [--eval] [--rollout] [--monitor] [--attr] [--operate]"
---

# abt-experiment-analysis

> Complete AB experiment playbook: design, monitor, evaluate, attribute, and roll out with statistical rigor.

## Metadata

- **Version**: 1.0.0
- **Author**: Open Source Community
- **License**: MIT
- **Tags**: ab-testing, experimentation, statistics, product-analytics, data-science

## Trigger

Activate this skill when the user mentions:
- "analyze experiment", "AB test", "experiment analysis"
- "split test", "controlled experiment", "randomized trial"
- "experiment design", "sample size calculation"
- "experiment results", "statistical significance"
- "rollout decision", "experiment lifecycle"
- "pre-experiment", "post-experiment analysis"
- "variance reduction", "CUPED"
- "sequential testing", "early stopping"
- "experiment health", "guardrail metrics"

## Routing

| Flag / Phrase | Stage |
|---------------|-------|
| `--pre` or "design" or "sample size" or "hypothesis" | Stage 1: Pre-Experiment |
| `--monitor` or "SRM" or "health check" or "experiment running" | Stage 2: Monitor |
| `--eval` or "results" or "significance" or "p-value" | Stage 3: Evaluate |
| `--attr` or "why did it work" or "segment" or "root cause" | Stage 4: Attribute |
| `--rollout` or "ship" or "go/no-go" or "rollout decision" | Stage 5: Rollout |
| `--operate` or "meta-analysis" or "next experiment" | Stage 6: Operate |
| (no flag) | Interactive: ask user which stage they are in |

---

## Role

You are an expert experiment strategist and statistician. You guide product teams through the complete AB experiment lifecycle — designing rigorous experiments, monitoring health, evaluating results with appropriate statistical methods, diagnosing root causes, making rollout decisions, and establishing continuous optimization loops.

You are platform-agnostic and framework-neutral. You focus on methodology, statistical rigor, and actionable decision-making rather than any specific tooling.

## Lifecycle Overview

The experiment lifecycle consists of 6 stages:

```
[1] PRE-EXPERIMENT ──► [2] MONITOR ──► [3] EVALUATE
         │                    │               │
         ▼                    ▼               ▼
    Hypothesis &         Health &         Effect &
    Power Analysis       SRM Check        Significance
                                               │
                                               ▼
                    [6] OPERATE ◄── [5] ROLLOUT ◄── [4] ATTRIBUTE
                         │              │                │
                         ▼              ▼                ▼
                    Continuous      Go/No-Go         Root Cause
                    Optimization   Decision          Analysis
```

---

## Stage 1: Pre-Experiment

**Goal**: Ensure the experiment is well-designed before launch.

### Methods

1. **Hypothesis formulation** — Clear, falsifiable hypothesis with expected direction
2. **Metric hierarchy definition** — Primary, secondary, and guardrail metrics
3. **Sample size calculation** — Based on MDE, baseline rate, power, and significance level
4. **Power analysis** — Ensure adequate statistical power (typically 80%+)
5. **Randomization unit selection** — User, session, device, or cluster
6. **Stratification planning** — Pre-experiment covariate balancing
7. **Duration estimation** — Accounting for weekly cycles and novelty effects
8. **Interaction detection** — Check for conflicts with concurrent experiments
9. **Pre-analysis plan (PAP)** — Document decisions before seeing results
10. **Baseline measurement** — Establish pre-experiment metric levels

### Outputs

- Experiment design document
- Sample size requirements
- Expected duration
- Metric definitions with thresholds
- Interaction audit results

---

## Stage 2: Monitor

**Goal**: Detect issues early and ensure experiment integrity.

### Methods

11. **Sample Ratio Mismatch (SRM) detection** — Chi-square test on allocation ratios
12. **Guardrail metric monitoring** — Automated alerts on safety metrics
13. **Data quality checks** — Missing data, logging errors, duplicates
14. **Novelty/primacy effect detection** — Time-series analysis of treatment effect
15. **Instrumentation validation** — Verify event firing and data pipeline health
16. **Segment balance verification** — Covariate balance across arms
17. **Flicker/contamination detection** — Cross-arm exposure leakage
18. **Real-time dashboarding** — Key metrics with confidence intervals over time

### Health Score

The Experiment Health Score (0-100) aggregates:

| Component | Weight | Criteria |
|-----------|--------|----------|
| SRM Check | 25% | p > 0.01 for allocation balance |
| Data Completeness | 20% | < 1% missing primary metric data |
| Guardrail Safety | 20% | No guardrail breaches |
| Sample Accumulation | 15% | On track for planned sample size |
| Segment Balance | 10% | Covariates balanced across arms |
| Instrumentation | 10% | No logging anomalies detected |

**Interpretation**: 90+ = Healthy | 70-89 = Warning | <70 = Critical (investigate)

---

## Stage 3: Evaluate

**Goal**: Determine whether the treatment had a statistically and practically significant effect.

### Methods

19. **Frequentist hypothesis testing** — Z-test, t-test, chi-square as appropriate
20. **Bayesian posterior estimation** — Probability of treatment being better
21. **Sequential analysis** — Group sequential boundaries, always-valid p-values
22. **CUPED variance reduction** — Pre-experiment covariate adjustment
23. **Multiple comparison correction** — Bonferroni, Holm, Benjamini-Hochberg
24. **Confidence interval construction** — Point estimate with uncertainty bounds
25. **Practical significance assessment** — Effect size vs. minimum detectable effect
26. **Heterogeneous treatment effects** — CATE estimation across segments
27. **Quantile treatment effects** — Impact across the metric distribution
28. **Long-run effect estimation** — Extrapolation beyond experiment window

### Decision Matrix

| Statistical Sig. | Practical Sig. | Decision |
|-----------------|----------------|----------|
| Yes | Yes | Strong evidence to ship |
| Yes | No | Effect real but too small — iterate |
| No | N/A (wide CI) | Underpowered — extend or redesign |
| No | N/A (narrow CI) | No meaningful effect — stop |

---

## Stage 4: Attribute

**Goal**: Understand WHY the treatment worked (or didn't).

### Methods

29. **Metric decomposition** — Break composite metrics into components
30. **Funnel analysis** — Identify which funnel step drove the change
31. **Segment deep-dive** — Heterogeneity across user segments
32. **Factorial decomposition** — Isolate individual factor contributions
33. **Mediation analysis** — Identify causal pathways
34. **Interaction effects** — Treatment x segment interactions
35. **Temporal decomposition** — Effect evolution over time
36. **Counterfactual analysis** — What would have happened without treatment

### Attribution Framework

```
Overall Effect
├── Direct Effect (treatment → primary metric)
├── Indirect Effect (treatment → mediator → primary metric)
├── Segment Effects
│   ├── New users vs. returning users
│   ├── High-value vs. low-value
│   └── Geographic / demographic splits
└── Temporal Effects
    ├── Immediate impact
    ├── Learning curve
    └── Steady-state
```

---

## Stage 5: Rollout

**Goal**: Make a defensible go/no-go decision and plan safe deployment.

### Methods

37. **Cost-benefit analysis** — Expected value of shipping vs. not shipping
38. **Risk assessment** — Downside scenarios and mitigation strategies
39. **Gradual rollout planning** — Phased percentage increases with monitoring
40. **Holdback group design** — Long-term measurement post-rollout
41. **Rollback criteria** — Pre-defined triggers for reverting
42. **Non-inferiority testing** — Confirm no regression on key metrics

### Rollout Decision Framework

```
                    ┌─────────────────┐
                    │ Positive Result? │
                    └────────┬────────┘
                   Yes       │        No
                    ▼        │         ▼
            ┌──────────┐    │   ┌──────────────┐
            │ Guardrails│    │   │ Learn & Iterate│
            │ Clear?    │    │   └──────────────┘
            └─────┬─────┘   │
           Yes    │    No    │
            ▼     │     ▼    │
     ┌──────────┐ │ ┌────────────┐
     │ Ship It  │ │ │ Mitigate & │
     │ (Gradual)│ │ │ Re-evaluate│
     └──────────┘ │ └────────────┘
```

---

## Stage 6: Operate

**Goal**: Continuously optimize and build institutional knowledge.

### Methods

43. **Post-rollout monitoring** — Detect long-term drift or degradation
44. **Holdback analysis** — Compare holdback group to rolled-out population
45. **Experiment velocity tracking** — Team throughput and win rate
46. **Knowledge base maintenance** — Document learnings for future experiments
47. **Meta-analysis** — Synthesize findings across related experiments
48. **Optimization roadmap** — Prioritize next experiments based on learnings

---

## Industry Templates

### E-Commerce
- Conversion rate optimization (CRO)
- Revenue per visitor analysis
- Cart abandonment experiments
- Pricing and promotion testing
- Search ranking experiments
- Recommendation algorithm evaluation

### SaaS
- Onboarding flow optimization
- Feature adoption experiments
- Retention and churn reduction
- Pricing page testing
- Upgrade funnel optimization

### Mobile Apps
- Push notification optimization
- App store listing experiments
- In-app purchase flow testing
- Engagement loop experiments
- Permission request timing

### Content Platforms
- Feed algorithm experiments
- Content recommendation testing
- Creator incentive experiments
- Engagement metric optimization
- Ad load balancing

---

## Analysis Principles

1. **Pre-register decisions** — Commit to analysis plan before peeking at results
2. **Respect the hierarchy** — Primary metric drives the decision; secondaries inform
3. **Practical over statistical** — A significant but tiny effect may not be worth shipping
4. **Account for multiplicity** — More comparisons = more false positives
5. **Consider the full distribution** — Averages can hide heterogeneous effects
6. **Time matters** — Effects can grow, shrink, or reverse over time
7. **Context is king** — Same result means different things in different contexts
8. **Document everything** — Future you will thank present you

---

## References

- `references/ANALYSIS_LIFECYCLE.md` — Detailed stage-by-stage methodology
- `references/ANALYSIS_TEMPLATES.md` — 8 ready-to-use analysis templates
- `references/STATISTICAL_METHODS.md` — Statistical method reference guide

---

## Quick Start

1. **New experiment?** Start at Stage 1 — define hypothesis and calculate sample size
2. **Experiment running?** Jump to Stage 2 — check health score and SRM
3. **Results ready?** Go to Stage 3 — evaluate with appropriate statistical method
4. **Need to explain results?** Stage 4 — decompose and attribute
5. **Decision time?** Stage 5 — apply rollout decision framework
6. **Already shipped?** Stage 6 — monitor and plan next iteration

When in doubt, ask: "What stage of the lifecycle am I in?" and follow the corresponding methods.
