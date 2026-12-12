---
date: "2026-12-10T00:00:00Z"
external_link: "https://malouche.github.io/edubn/"
image:
  focal_point: Smart
  preview_only: false
summary: "R package edubn: tiered categorical Bayesian networks for equity questions in education research. Tier blacklists forbid arcs into earlier tiers, the structure is averaged over bootstrap resamples, and interventional effects are computed exactly on the mutilated network. Sample-size guidance, a verification checklist, a check for releasing synthetic data and a Word report complete the workflow."
tags:
- r-package
- bayesian-networks
- education-research
- equity
- reproducible-research
- current
title: "edubn: Tiered Bayesian Networks for Equity in Education (R package)"
---

**edubn** runs the tiered categorical Bayesian-network workflow of the accompanying tutorial. It takes a survey file with categorical variables and an ordering of those variables into temporal tiers, learns a network by bootstrap averaging with `bnlearn`, answers six kinds of equity question, computes interventional effects exactly with `gRain`, and writes a Word report.

Every learning function prints the diagnostics a reader needs to judge the result: arcs dropped at the threshold or to avoid a cycle, directions the data do not identify, sparse conditional probability tables, how far the intervals account for uncertainty about the structure, and the support that the tutorial's simulation study gives at the sample size and number of nodes.

```r
library(edubn)
d    <- bn_data(f, tiers, levels = lev)
fit  <- bn_learn(d, seed = 20261211)
eff  <- bn_effect(fit, "EngLC", Y, interval = "bma", seed = 20261225)
bn_check(fit, effects = eff)
bn_report(fit, "edubn_report.docx", effects = eff)
```

The package ships a synthetic file of 92 rows that contains no real respondent. Not every survey fits: clustered or multilevel data, survey weights, longitudinal waves and continuous nodes are not supported, and test results are associations unless the stated causal assumptions hold.

Package website: <https://malouche.github.io/edubn/>. Source: <https://github.com/malouche/edubn>. Version 0.1.0, MIT licence. If you prefer not to write the calls by hand, use the [code helper](https://malouche.github.io/edubn/code-helper.html).
