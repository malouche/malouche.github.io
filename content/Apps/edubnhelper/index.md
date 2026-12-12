---
date: "2026-12-10T00:00:00Z"
external_link: "https://malouche.github.io/edubn/code-helper.html"
image:
  focal_point: Smart
  preview_only: false
summary: "A web form that writes the edubn R script for you. Describe your variables and tiers, tick what to run, and copy the finished code. It runs in the browser and sends nothing anywhere."
tags:
- r-package
- bayesian-networks
- education-research
- teaching
- web-app
- current
title: "edubn Code Helper: Write the R Script from a Short Form"
---

The **edubn code helper** is a page on the package website that writes the edubn script from a short form. The user gives the data (the example file, or the column names of their own CSV), arranges the variables into tiers and sets the order of their levels, and then ticks what to run: the network, sensitivity analysis, equity questions, effects, the checklist and the Word report. The page returns the code to paste into R, along with the list of packages the script needs.

It runs in the browser and the file is read on the page only. Nothing is uploaded or stored.

It goes with the [edubn package](https://malouche.github.io/edubn/); the source is at <https://github.com/malouche/edubn>.
