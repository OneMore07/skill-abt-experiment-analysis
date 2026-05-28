# abt-策略产品实验通用分析

> Run tighter AB experiments. Make better rollout decisions.

Most teams analyze only the headline metric. **abt-策略产品实验通用分析** guides you through the full experiment lifecycle — from hypothesis to gradual rollout — so you stop missing the signals that matter.

---

## Who this is for

- **Product managers** who run experiments and want structured, defensible analysis
- **Data analysts** who need a repeatable methodology across different platforms
- **Growth teams** tired of "it worked in staging, why is prod different?"

Works with any experimentation platform. No vendor lock-in.

---

## What it does

```
┌──────────────┐    ┌──────────┐    ┌──────────┐    ┌───────────┐
│PRE-EXPERIMENT│───►│ MONITOR  │───►│ EVALUATE │───►│ ATTRIBUTE │
│              │    │          │    │          │    │           │
│ Hypothesis   │    │ SRM Check│    │ Sig test │    │ Root cause│
│ Sample size  │    │ Health   │    │ Effect   │    │ Segment   │
│ Power calc   │    │ Guardrail│    │ Bayes/   │    │ Mediation │
│              │    │          │    │ Freq     │    │           │
└──────────────┘    └──────────┘    └──────────┘    └─────┬─────┘
                                                           │
                    ┌──────────┐    ┌──────────┐          │
                    │ OPERATE  │◄───│ ROLLOUT  │◄─────────┘
                    │          │    │          │
                    │ Meta-    │    │ Go/No-Go │
                    │ analysis │    │ Gradual  │
                    │ Next exp │    │ Holdback │
                    └──────────┘    └──────────┘
```

---

## Quick start

Just describe your situation. The skill routes to the right stage automatically:

```
"Help me design an AB test for our checkout flow redesign"
→ Stage 1: Hypothesis formation, metric selection, sample size

"My experiment ran 2 weeks. Treatment is +2.1% CVR, p=0.038"
→ Stage 3+4: Significance check, effect size, segment drill-down

"Results are mixed — desktop up, mobile flat. Should we ship?"
→ Stage 5: Rollout decision framework with risk assessment
```

Or use the skill directly:

```bash
/abt-策略产品实验通用分析                 # interactive mode
/abt-策略产品实验通用分析 --pre           # design phase
/abt-策略产品实验通用分析 --eval          # analysis phase
/abt-策略产品实验通用分析 --rollout       # decision phase
```

---

## The 8 analysis templates

| Template | When to use |
|----------|-------------|
| **Full 8-Dimension** | Final read-out before any rollout decision |
| **Three-Layer Drill-Down** | Surface metric moved — find out why |
| **Pre-Experiment Baseline** | Set up measurement before launch |
| **Negative Result Diagnosis** | It didn't work — understand exactly why |
| **Hypothesis-Verification Matrix** | Multiple hypotheses in one experiment |
| **Pareto Optimization** | Find the 20% of segments driving 80% of lift |
| **Non-Inferiority Test** | Prove a simplification doesn't hurt conversion |
| **Seasonal Comparison** | Account for holiday or weekly patterns |

---

## Experiment Health Score

Before trusting any result, the skill runs a real-time health check:

```
Health Score: 73/100  ⚠️ Proceed with caution

✅ Sample accumulation rate: normal
✅ Data completeness: 99.2%
⚠️ Sample Ratio Mismatch: detected (p=0.031)
⚠️ Guardrail metric: latency +8ms above threshold
❌ Segment balance: mobile/desktop split shifted mid-experiment
```

A low health score means your results are unreliable — catch this before your read-out, not after.

---

## Statistical coverage

| Category | Methods |
|----------|---------|
| **Frequentist** | Z-test, t-test, chi-square, Bonferroni, Benjamini-Hochberg |
| **Bayesian** | Posterior probability, credible intervals, early stopping |
| **Sequential** | Group sequential testing, always-valid p-values |
| **Variance reduction** | CUPED, stratification, post-stratification |
| **Power** | Sample size, MDE calculation, power curves |

---

## Industry patterns

Pre-configured analysis patterns for common experiment types:

- **E-commerce** — conversion rate, revenue per user, cart abandonment, pricing tests
- **SaaS** — onboarding completion, feature adoption, trial-to-paid, retention
- **Mobile apps** — push notification CTR, in-app purchase, session depth
- **Content platforms** — feed ranking, engagement rate, content diversity

---

## Installation

```bash
# Global (available in all projects)
cp -r abt-策略产品实验通用分析/ ~/.claude/skills/abt-策略产品实验通用分析/

# Per-project
cp -r abt-策略产品实验通用分析/ /your/project/.agents/skills/abt-策略产品实验通用分析/
```

Activate by saying "analyze my AB experiment" or via `/abt-策略产品实验通用分析`.

---

## File structure

```
abt-策略产品实验通用分析/
├── SKILL.md                        # Skill entry point and routing logic
├── README.md                       # This file
└── references/
    ├── ANALYSIS_LIFECYCLE.md       # 6-stage methodology with 40+ methods
    ├── ANALYSIS_TEMPLATES.md       # 8 analysis templates with output formats
    └── STATISTICAL_METHODS.md      # Statistical reference with decision rules
```

---

## License

MIT — use it, fork it, build on it.
