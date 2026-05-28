# Statistical Methods Reference

A comprehensive reference for statistical methods used in AB experiment analysis. Covers frequentist, Bayesian, and sequential approaches with formulas, assumptions, and decision guidance.

---

## 1 Frequentist Hypothesis Testing

### 1.1 Z-test for Proportions (Two-sample)

**Use case**: Comparing conversion rates between treatment and control.

**Formula**:
```
Z = (p1 - p2) / SE
SE = sqrt(p_pooled * (1 - p_pooled) * (1/n1 + 1/n2))
p_pooled = (x1 + x2) / (n1 + n2)
```

**Assumptions**:
- Independent observations
- Large sample (n*p > 5 and n*(1-p) > 5)
- Random assignment

**Decision rules**:
- |Z| > 1.645: p < 0.10 (90% confidence)
- |Z| > 1.960: p < 0.05 (95% confidence)
- |Z| > 2.576: p < 0.01 (99% confidence)

### 1.2 Z-test for Continuous Metrics

**Use case**: Comparing means (e.g., revenue per user, session duration).

**Formula**:
```
Z = (x_bar1 - x_bar2) / SE
SE = sqrt(s1^2/n1 + s2^2/n2)
```

**Note**: For highly skewed metrics (e.g., revenue), consider:
- Log transformation
- Winsorization (cap at 99th percentile)
- Delta method for ratios
- Bootstrap confidence intervals

### 1.3 Chi-square Test for Randomization Balance

**Use case**: Verifying that randomization produced balanced groups.

**Formula**:
```
chi2 = sum((O_i - E_i)^2 / E_i)
df = (rows - 1) * (cols - 1)
```

**Interpretation**:
- p > 0.05: Groups are balanced (no evidence of imbalance)
- p < 0.01: Significant imbalance, investigate randomization

### 1.4 Multiple Testing Correction

When testing multiple metrics or segments simultaneously:

| Method | Formula | Use case |
|--------|---------|----------|
| Bonferroni | alpha_adj = alpha / k | Conservative; few comparisons |
| Holm-Bonferroni | Step-down procedure | Less conservative than Bonferroni |
| Benjamini-Hochberg | Controls FDR at q | Many comparisons; exploratory |
| Pre-registration | Designate 1 primary metric | Best practice; no correction needed for primary |

**Recommendation**: Pre-register one primary metric (no correction needed). Apply Benjamini-Hochberg to secondary metrics.

---

## 2 Sample Size and Power Analysis

### 2.1 Sample Size for Proportions

**Formula**:
```
n_per_group = (Z_alpha/2 + Z_beta)^2 * 2 * p * (1-p) / delta^2
```

Where:
- Z_alpha/2 = 1.96 for 95% confidence (two-sided)
- Z_beta = 0.84 for 80% power; 1.28 for 90% power
- p = baseline conversion rate
- delta = minimum detectable effect (absolute)

**Quick reference table** (alpha=0.05, power=80%, two-sided):

| Baseline CVR | MDE (relative) | MDE (absolute) | n per group |
|-------------|----------------|----------------|-------------|
| 2% | 10% | 0.2% | 392,000 |
| 2% | 20% | 0.4% | 98,000 |
| 5% | 10% | 0.5% | 152,000 |
| 5% | 20% | 1.0% | 38,000 |
| 10% | 5% | 0.5% | 288,000 |
| 10% | 10% | 1.0% | 72,000 |
| 20% | 5% | 1.0% | 256,000 |
| 20% | 10% | 2.0% | 64,000 |

### 2.2 Sample Size for Continuous Metrics

**Formula**:
```
n_per_group = (Z_alpha/2 + Z_beta)^2 * 2 * sigma^2 / delta^2
```

Where sigma is the standard deviation of the metric.

**Practical tip**: Estimate sigma from historical data (at least 30 days, excluding anomalies).

### 2.3 Duration Planning

```
Minimum days = n_per_group * num_groups / daily_eligible_traffic
```

**Constraints**:
- Minimum 7 days (capture weekly seasonality)
- Minimum 14 days recommended (capture biweekly patterns)
- Maximum 90 days (avoid long-running experiment fatigue)
- Exclude known anomaly periods (holidays, outages) from calculation

### 2.4 Power for Ratio Metrics (Delta Method)

For metrics like revenue-per-user (ratio of two random variables):

```
Var(Y/X) ≈ (1/mu_X^2) * [Var(Y) - 2*(mu_Y/mu_X)*Cov(X,Y) + (mu_Y/mu_X)^2 * Var(X)]
```

Use this variance estimate in the standard sample size formula.

---

## 3 Bayesian Methods

### 3.1 Beta-Binomial Model (Conversion Rates)

**Prior**: Beta(alpha_0, beta_0) — typically Beta(1,1) for uninformative prior

**Posterior after observing x successes in n trials**:
```
Posterior = Beta(alpha_0 + x, beta_0 + n - x)
```

**Key outputs**:
- P(treatment > control) = probability that treatment CVR exceeds control
- Credible interval: central 95% of the posterior distribution
- Expected loss: E[max(control - treatment, 0)]

**Decision rule** (example):
- Ship if P(treatment > control) > 0.95
- Or ship if expected loss < 0.1% (risk-based threshold)

### 3.2 Normal-Normal Model (Continuous Metrics)

**Prior**: Normal(mu_0, sigma_0^2)

**Posterior**:
```
mu_posterior = (mu_0/sigma_0^2 + n*x_bar/sigma^2) / (1/sigma_0^2 + n/sigma^2)
sigma_posterior^2 = 1 / (1/sigma_0^2 + n/sigma^2)
```

For large samples with uninformative priors, the posterior approximates the frequentist confidence interval.

### 3.3 Bayesian vs. Frequentist Decision Guide

| Criterion | Frequentist | Bayesian |
|-----------|-------------|----------|
| Interpretation | "If null is true, probability of this extreme data" | "Probability treatment is better given data" |
| Sequential peeking | Inflates Type I error without correction | Naturally handles sequential updates |
| Prior knowledge | Not incorporated | Can incorporate historical experiment data |
| Decision framework | Binary (significant/not) | Continuous (probability + expected loss) |
| Sample size | Fixed in advance | Can stop when posterior is decisive |
| Communication | p-values often misunderstood | Probabilities more intuitive for stakeholders |

**Recommendation**: Use Bayesian for sequential decisions and stakeholder communication. Use frequentist for regulatory/publication contexts and when priors are controversial.

---

## 4 Sequential Testing

### 4.1 Group Sequential Designs

Allow interim analyses at pre-specified time points while controlling overall Type I error.

**O'Brien-Fleming boundaries** (conservative early, lenient late):
```
Boundary at look k of K: Z_k = Z_alpha / sqrt(k/K)
```

| Look (of 5) | Information fraction | O'Brien-Fleming boundary |
|-------------|---------------------|--------------------------|
| 1 | 20% | 4.56 |
| 2 | 40% | 3.23 |
| 3 | 60% | 2.63 |
| 4 | 80% | 2.28 |
| 5 | 100% | 2.04 |

**Pocock boundaries** (constant boundary):
```
All looks use the same critical value (adjusted for number of looks)
5 looks: Z_crit = 2.41 at each look
```

### 4.2 Alpha Spending Functions

More flexible than fixed boundaries. Define how alpha is "spent" across looks.

**Lan-DeMets (O'Brien-Fleming type)**:
```
alpha_spent(t) = 2 * (1 - Phi(Z_alpha/2 / sqrt(t)))
```

**Lan-DeMets (Pocock type)**:
```
alpha_spent(t) = alpha * ln(1 + (e-1)*t)
```

Where t = information fraction (0 to 1).

### 4.3 Always-Valid Confidence Sequences

For continuous monitoring without pre-specified looks:

```
CI_t = x_bar_t ± sqrt(2 * sigma^2 * (log(log(n_t)) + C) / n_t)
```

These provide valid coverage at any stopping time, at the cost of wider intervals.

### 4.4 When to Use Sequential Methods

- **Use when**: Opportunity cost of running too long is high; early stopping for harm is important; business needs fast decisions
- **Avoid when**: Sample size is very small; effect sizes are expected to be tiny; regulatory requirements demand fixed-sample analysis

---

## 5 Variance Reduction Techniques

### 5.1 CUPED (Controlled-experiment Using Pre-Experiment Data)

**Core idea**: Use pre-experiment data as a covariate to reduce variance.

**Formula**:
```
Y_adjusted = Y - theta * (X - E[X])
theta = Cov(X, Y) / Var(X)
Var(Y_adjusted) = Var(Y) * (1 - rho^2)
```

Where:
- Y = post-experiment metric
- X = pre-experiment metric (same metric, prior period)
- rho = correlation between X and Y

**Variance reduction**: (1 - rho^2). If rho = 0.7, variance reduces by 51%.

**Requirements**:
- Pre-experiment data must be independent of treatment assignment
- Works best when pre/post metrics are highly correlated
- Typical correlations: 0.3-0.7 for most product metrics

### 5.2 Stratified Sampling

**Method**: Stratify by a known covariate (e.g., country, platform), compute treatment effect within each stratum, then combine with inverse-variance weighting.

**Variance reduction**: Proportional to between-stratum variance.

### 5.3 Winsorization

**Method**: Cap extreme values at a percentile (e.g., 99th) to reduce variance from outliers.

```
Y_winsorized = min(max(Y, P_1), P_99)
```

**Trade-off**: Reduces variance but introduces bias. Use when outliers are measurement errors or extreme edge cases.

### 5.4 Metric Transformation

| Transformation | When to use | Effect |
|---------------|-------------|--------|
| Log(Y+1) | Right-skewed metrics (revenue) | Normalizes distribution |
| Rank transform | Heavy-tailed distributions | Robust to outliers |
| Indicator (Y > 0) | Sparse metrics (purchases) | Converts to proportion test |
| Capped ratio | Ratio metrics with small denominators | Stabilizes variance |

---

## 6 Non-inferiority and Equivalence Testing

### 6.1 Non-inferiority Test

**Hypothesis**:
- H0: treatment - control <= -delta (treatment is inferior)
- H1: treatment - control > -delta (treatment is non-inferior)

**Procedure**:
1. Compute 95% CI of (treatment - control)
2. If lower bound > -delta: reject H0, conclude non-inferiority

**Choosing delta**:
- Should represent the smallest clinically/business-meaningful difference
- Typical values: 0.5-2% for conversion rates, 1-5% for revenue metrics
- Must be agreed upon before the experiment

### 6.2 Equivalence Test (TOST)

**Two One-Sided Tests**: Simultaneously test that the effect is > -delta AND < +delta.

```
Reject H0 (not equivalent) if:
  Lower bound of CI > -delta  AND  Upper bound of CI < +delta
```

**Use case**: Confirming that a refactoring or migration has no effect.

### 6.3 Practical Significance vs. Statistical Significance

| Scenario | Statistically significant? | Practically significant? | Action |
|----------|---------------------------|-------------------------|--------|
| Large effect, large sample | Yes | Yes | Ship |
| Small effect, large sample | Yes | Maybe not | Evaluate ROI |
| Large effect, small sample | No (underpowered) | Potentially | Extend experiment |
| Small effect, small sample | No | No | Kill or redesign |

---

## 7 Advanced Topics

### 7.1 Interaction Effects and Heterogeneous Treatment Effects

**Detection**: Run the experiment analysis within subgroups (segments, platforms, user tiers).

**Caution**: Subgroup analyses are exploratory unless pre-registered. Apply multiple testing corrections.

**Methods**:
- Stratified analysis with interaction terms
- Causal forests (machine learning approach)
- Quantile treatment effects

### 7.2 Interference and Network Effects

When users interact (social networks, marketplaces), SUTVA (Stable Unit Treatment Value Assumption) may be violated.

**Approaches**:
- Cluster randomization (randomize by group, not individual)
- Ego-network randomization
- Switchback designs (randomize by time period)

### 7.3 Long-term Effects Estimation

Short experiments may miss long-term impacts. Approaches:

- **Holdback groups**: Keep a small % in control permanently
- **Surrogate metrics**: Identify short-term metrics that predict long-term outcomes
- **Cohort analysis**: Track experiment cohorts over extended periods

### 7.4 Ratio Metrics and the Delta Method

For metrics like revenue-per-session or clicks-per-impression:

```
Var(ratio) ≈ (1/mu_denom^2) * [Var(num) - 2*ratio*Cov(num,denom) + ratio^2*Var(denom)]
SE(ratio_diff) = sqrt(Var(ratio_treatment)/n_t + Var(ratio_control)/n_c)
```

**Alternative**: Linearization — convert ratio to per-user metric using Taylor expansion.

### 7.5 Triggering and Dilution

When only a fraction of assigned users actually encounter the change:

- **Intent-to-treat (ITT)**: Analyze all assigned users (conservative, unbiased)
- **Per-protocol**: Analyze only triggered users (larger effect estimate, potential bias)
- **CACE/LATE**: Complier Average Causal Effect — adjusts for triggering rate

```
CACE = ITT_effect / triggering_rate
```

---

## 8 Decision Framework Summary

```
Experiment Complete
       │
       ▼
Is data quality confirmed? ──No──→ Fix issues, extend experiment
       │ Yes
       ▼
Primary metric significant? ──No──→ Non-inferiority test
       │ Yes                              │
       ▼                           Passes? ──No──→ Underpowered or true null
Are guardrails safe? ──No──→           │ Yes          → Extend or kill
       │ Yes              │            ▼
       ▼                  │     Other benefits? ──No──→ Do not ship
Is decay acceptable?      │            │ Yes
       │ Yes              │            ▼
       ▼                  │         Ship (with monitoring)
Ship with confidence      │
       │                  ▼
       │            Investigate guardrail violation
       │            → Can it be mitigated? → Ship with mitigation
       │            → Cannot mitigate? → Iterate or kill
       ▼
Post-rollout monitoring (2-4 weeks)
```

---

## 9 Common Pitfalls

| Pitfall | Description | Prevention |
|---------|-------------|------------|
| Peeking | Checking results repeatedly inflates false positives | Use sequential methods or pre-commit to analysis date |
| HARKing | Hypothesizing After Results are Known | Pre-register primary metric and hypothesis |
| p-hacking | Trying multiple analyses until p < 0.05 | Correction for multiple comparisons |
| Survivorship bias | Analyzing only users who completed the flow | Use intent-to-treat analysis |
| Simpson's paradox | Aggregate hides segment-level effects | Always check key segments |
| Novelty/primacy effects | Early results don't represent steady state | Run for 2-4 weeks minimum |
| Underpowered tests | Concluding "no effect" from non-significant result | Power analysis before launch |
| Metric gaming | Optimizing proxy at expense of true goal | Include guardrail metrics |
