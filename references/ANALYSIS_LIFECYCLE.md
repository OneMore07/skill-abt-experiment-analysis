# Analysis Lifecycle Reference

Detailed methodology for each stage of the AB experiment lifecycle.

---

## Stage Flow

```
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│ 1. PRE-        │────►│ 2. MONITOR     │────►│ 3. EVALUATE    │
│    EXPERIMENT  │     │                │     │                │
│                │     │ Decision Point:│     │ Decision Point:│
│ Exit: Design   │     │ Continue or    │     │ Significant or │
│ approved       │     │ abort?         │     │ not?           │
└────────────────┘     └────────────────┘     └───────┬────────┘
                                                       │
                              ┌─────────────────────────┤
                              │                         │
                              ▼                         ▼
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│ 6. OPERATE     │◄────│ 5. ROLLOUT     │◄────│ 4. ATTRIBUTE   │
│                │     │                │     │                │
│ Decision Point:│     │ Decision Point:│     │ Decision Point:│
│ Next experiment│     │ Ship, iterate, │     │ Cause identified│
│ or retire?     │     │ or kill?       │     │ or need more?  │
└────────────────┘     └────────────────┘     └────────────────┘
```

---

## Stage 1: Pre-Experiment

### Goal
Design a rigorous experiment that will yield actionable results regardless of outcome.

### Detailed Methods

**Hypothesis Formulation**
- Structure: "If we [change X], then [metric Y] will [increase/decrease] by [Z amount] because [mechanism]"
- Must be falsifiable — define what "no effect" looks like
- Include directionality — one-sided vs. two-sided test decision

**Metric Hierarchy**
- Primary metric: The ONE metric that decides ship/no-ship (e.g., revenue per user)
- Secondary metrics: Supporting evidence (e.g., conversion rate, AOV, sessions)
- Guardrail metrics: Must not degrade (e.g., page load time, error rate, bounce rate)
- Diagnostic metrics: Help explain results but don't drive decisions

**Sample Size Calculation**
- Inputs: baseline rate, MDE, significance level (alpha), power (1-beta)
- Formula (proportions): n = (Z_alpha/2 + Z_beta)^2 * (p1(1-p1) + p2(1-p2)) / (p1-p2)^2
- Rule of thumb: smaller MDE = larger sample = longer experiment
- Account for: multiple variants, stratification, clustering

**Duration Planning**
- Minimum: 1 full business cycle (typically 7 days)
- Recommended: 2-4 weeks for most consumer experiments
- Factors: day-of-week effects, paydays, seasonal patterns
- Never end mid-week unless pre-planned

### Pitfalls
- Vague hypotheses that can't be falsified
- Too many primary metrics (pick ONE)
- Underpowered experiments (sample too small for desired MDE)
- Ignoring interaction effects with concurrent experiments
- No pre-analysis plan leading to post-hoc rationalization

### Exit Criteria
- [ ] Hypothesis documented and falsifiable
- [ ] Primary metric selected with MDE defined
- [ ] Sample size calculated and achievable
- [ ] Duration planned (minimum 7 days)
- [ ] Interaction check completed
- [ ] Pre-analysis plan written

---

## Stage 2: Monitor

### Goal
Ensure experiment integrity and detect problems before they corrupt results.

### Detailed Methods

**SRM Detection**
- Run chi-square test daily: compare observed vs. expected allocation
- Threshold: p < 0.01 indicates likely SRM
- Common causes: bot filtering, redirect failures, caching issues
- Action on SRM: STOP analysis, diagnose root cause first

**Health Score Calculation**
- Compute daily, trend over time
- Alert thresholds: Warning at 70, Critical at 50
- Components weighted by impact on result validity
- Automated alerts to experiment owner

**Novelty Effect Detection**
- Plot treatment effect by day since exposure
- Look for: declining effect (novelty wearing off) or increasing effect (learning)
- Method: regression of effect size on days-since-first-exposure
- If detected: extend experiment, report steady-state estimate

**Data Quality Monitoring**
- Missing data rate by variant (should be equal)
- Event volume anomalies (sudden drops/spikes)
- Duplicate event detection
- Timestamp consistency checks

### Pitfalls
- Peeking at results without proper sequential testing adjustment
- Ignoring SRM because "results look good"
- Not monitoring guardrail metrics continuously
- Stopping too early based on initial significance

### Decision Points
- **Continue**: Health score > 70, no SRM, sample accumulating on schedule
- **Investigate**: Health score 50-70, minor anomalies detected
- **Abort**: SRM confirmed, data pipeline broken, guardrail breached severely

---

## Stage 3: Evaluate

### Goal
Determine the true treatment effect with appropriate statistical rigor.

### Detailed Methods

**Method Selection Guide**
- Binary outcome (conversion) → Z-test for proportions or Bayesian beta-binomial
- Continuous outcome (revenue) → t-test or Bayesian normal model
- Count outcome (page views) → Poisson or negative binomial test
- Time-to-event (retention) → Log-rank test or Cox regression
- High variance metric → CUPED or stratified analysis

**CUPED Implementation**
- Select pre-experiment covariate correlated with outcome
- Compute adjusted metric: Y_adj = Y - theta * (X - E[X])
- theta = Cov(X, Y) / Var(X)
- Variance reduction proportional to correlation squared
- Typical reduction: 20-50% depending on metric stability

**Sequential Testing**
- Use when you need to peek at results before planned end
- Group sequential: O'Brien-Fleming or Pocock boundaries
- Always-valid p-values: allow continuous monitoring without inflation
- Trade-off: slightly less power for flexibility to stop early

**Multiple Comparison Handling**
- 1 primary metric: no correction needed for the decision metric
- Multiple secondary metrics: apply Benjamini-Hochberg (FDR control)
- Multiple variants: Dunnett's test (compare each to control)
- Subgroup analyses: treat as exploratory, flag for confirmation

### Pitfalls
- Using wrong test for the data type
- Ignoring non-normality in small samples
- Not accounting for clustering (if randomization unit != analysis unit)
- Declaring "no effect" when actually underpowered
- Cherry-picking significant subgroups

### Decision Points
- **Ship (Stage 5)**: Statistically significant AND practically meaningful
- **Iterate**: Significant but effect too small, or promising direction
- **Stop**: Not significant with narrow CI (true null), or negative effect
- **Extend**: Not significant with wide CI (underpowered)

---

## Stage 4: Attribute

### Goal
Understand the causal mechanism behind the observed effect.

### Detailed Methods

**Metric Decomposition**
- Revenue = Users x Conversion Rate x Average Order Value
- Identify which component drove the overall change
- Use multiplicative decomposition for ratio metrics
- Additive decomposition for sum metrics

**Funnel Analysis**
- Map the user journey through discrete steps
- Measure treatment effect at each step
- Identify: where the effect originates, where it amplifies/dampens
- Look for compensating effects (one step up, another down)

**Segment Analysis**
- Pre-defined segments (from pre-analysis plan): new/returning, geo, device
- Compute treatment effect within each segment
- Test for interaction: is the effect significantly different across segments?
- Beware: more segments = more false discoveries

**Mediation Analysis**
- Total effect = Direct effect + Indirect effect (through mediator)
- Example: New UI → increased engagement → increased conversion
- Method: Baron-Kenny steps or causal mediation analysis
- Requires: temporal ordering and no unmeasured confounders

### Pitfalls
- Confusing correlation with causation in segment analysis
- Data dredging — testing every possible segment
- Ignoring Simpson's paradox (segment effects vs. overall)
- Over-attributing to a single cause when multiple factors contribute

### Decision Points
- **Cause clear**: Proceed to rollout with confidence
- **Cause unclear**: Run follow-up experiment to isolate mechanism
- **Mixed signals**: Consider partial rollout or segment-specific deployment

---

## Stage 5: Rollout

### Goal
Safely deploy the winning treatment to the full population.

### Detailed Methods

**Gradual Rollout Plan**
- Phase 1: 10% (1-2 days) — catch critical bugs
- Phase 2: 25% (2-3 days) — validate metrics at scale
- Phase 3: 50% (3-5 days) — confirm no degradation
- Phase 4: 100% — full deployment
- At each phase: check guardrails, compare to experiment results

**Holdback Group**
- Reserve 1-5% of users in control permanently
- Purpose: measure long-term effects, detect drift
- Duration: 4-12 weeks post-rollout
- Analyze: does the effect persist, grow, or decay?

**Non-Inferiority Testing**
- Used when: migrating systems, simplifying features, cost reduction
- H0: new version is worse by more than margin delta
- H1: new version is no worse than delta below current
- Requires: pre-specified non-inferiority margin

**Rollback Criteria**
- Define BEFORE rollout: specific metric thresholds that trigger revert
- Example: "Revert if error rate exceeds 2x baseline for >1 hour"
- Automated monitoring with alerting
- Clear ownership: who has authority to rollback?

### Pitfalls
- Rolling out too fast without monitoring
- No rollback plan
- Ignoring long-term effects (holdback shows decay)
- Not documenting the decision rationale

### Decision Points
- **Full rollout**: All phases pass, metrics stable
- **Partial rollout**: Works for some segments, not others
- **Revert**: Guardrail breach or unexpected degradation at scale
- **Iterate**: Results weaker at scale, need optimization

---

## Stage 6: Operate

### Goal
Extract maximum learning and plan the next optimization cycle.

### Detailed Methods

**Post-Rollout Monitoring**
- Continue tracking primary metric for 4+ weeks post-rollout
- Compare to experiment-period lift — is it sustained?
- Watch for: novelty decay, competitive response, ecosystem effects
- Set up automated anomaly detection

**Meta-Analysis**
- Aggregate learnings across related experiments
- Identify patterns: what types of changes tend to work?
- Compute average effect sizes by category
- Build institutional knowledge base

**Experiment Velocity**
- Track: experiments launched per week/month
- Win rate: % of experiments with positive, significant results
- Average effect size of winners
- Time from idea to conclusion
- Goal: increase velocity while maintaining rigor

**Knowledge Documentation**
- For each experiment, record: hypothesis, result, key learning
- Tag by: feature area, metric impacted, mechanism
- Make searchable for future experiment planning
- Review quarterly: what themes emerge?

### Pitfalls
- Declaring victory and never checking again
- Not documenting negative results (publication bias)
- Optimizing for experiment count over quality
- Failing to connect learnings across experiments

### Decision Points
- **Next experiment**: Clear follow-up hypothesis from current learnings
- **Retire**: Feature stable, no further optimization expected
- **Revisit**: External change (market, product) warrants re-testing

---

## Cross-Stage Principles

1. **Each stage has explicit exit criteria** — don't advance without meeting them
2. **Decisions are documented** — future teams can understand the reasoning
3. **Stages can loop** — attribution may send you back to evaluation with new cuts
4. **Not every experiment needs all stages** — simple tests can skip attribution
5. **The lifecycle is a framework, not a straitjacket** — adapt to context
