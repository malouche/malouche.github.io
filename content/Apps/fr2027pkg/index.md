---
date: "2026-12-12T00:00:00Z"
external_link: "https://malouche.github.io/fr2027/"
image:
  caption: "A chart from the package, drawn on its fictional demo data: the chance of being elected."
  focal_point: Smart
  preview_only: false
summary: "R package fr2027: polls, forecasts, comparisons and scenarios for the 2027 French presidential election, in English and French. It downloads the published tables of the Electoral Climate project and gives briefs, side-by-side candidate comparisons, publication-ready charts with the credit line, spreadsheet exports, and a scenario engine for questions such as what happens if a candidate withdraws."
tags:
- r-package
- elections-public-data
- elections
- polls
- bayesian
- reproducible-research
- current
title: "fr2027: R Package for the 2027 French Presidential Election"
---

**fr2027** is the R client for the [Electoral Climate 2027](https://fr2027-electoral-climate.netlify.app/) project. It downloads the project's published tables (national voting-intention polls, the state-space poll average, daily first-round and run-off forecasts, candidate metadata and the event calendar) into a local cache and helps journalists, students, researchers and citizens read them. Output is in French or English.

## Try it

```r
install.packages("pak"); pak::pak("malouche/fr2027")

library(fr2027)
fr_tour()        # a guided tour on fictional demo data
fr_update()      # download the latest data
fr_snapshot()    # the race at a glance
fr_compare(c("Le Pen", "Philippe"))
fr_scenario(drop = "Retailleau")   # what if a candidate withdrew?
```

## What it offers

- **Comparison.** Candidates can be named as you would say them, in any case, with or without accents.
- **Honest uncertainty.** Intervals throughout; a move is called clear only when it goes beyond the polling noise.
- **Credit built in.** Every chart carries its source, licence and data date.
- **Scenario engine.** Conditions a joint sample of simulated first-round results on a hypothesis (a withdrawal, a finalist pairing, a shift in support) and returns the implied probabilities of qualifying and winning.
- **Reproducible.** A release can be pinned by its date to rerun an analysis later.

Package website and documentation: <https://malouche.github.io/fr2027/>. Source: <https://github.com/malouche/fr2027>. Version 0.1.1, MIT licence; the data are released under CC BY-SA 4.0.
