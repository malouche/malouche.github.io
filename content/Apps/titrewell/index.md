---
date: "2026-12-09T00:00:00Z"
external_link: "https://titrewell.netlify.app/"
image:
  caption: "Titrewell gathers the laboratory apps in one bilingual (English and Arabic) site."
  focal_point: Smart
  preview_only: false
summary: "One bilingual (English and Arabic) site that gathers the laboratory apps: CellCalc, MizanLab, BlotLab and HemoVision Pro. It runs in the browser, works offline once opened, and can be installed on a phone or computer. © 2026 Dhafer Malouche and Aisha Al-Khinji, all rights reserved."
tags:
- laboratory-tools
- teaching
- education
- calculator
- arabic
- pwa
- web-app
- current
title: "Titrewell: Lab Calculations, Measured Well"
---

**Titrewell** brings the laboratory apps of this page together in one site, in English and in Arabic, with a light and a dark theme.

## The tools it holds

| Tool | What it does |
|---|---|
| **CellCalc** | Solution mass and volume, dilutions (C₁V₁ = C₂V₂), serial dilutions, cell seeding, cell counting, doubling time and centrifuge speed, each with a worked solution. |
| **MizanLab** | Concentration converter, molar mass, percent solutions, buffer recipes, and centrifuge rpm ↔ ×g. |
| **BlotLab** | An eight-step Western blot guide with checklists and timers, plus gel recipe and sample loading calculators. |
| **HemoVision Pro** | A virtual haemocytometer: count cells and get viability, cell density and subculturing volumes. |

The separate Dilution Calculator was folded into CellCalc, whose own C₁V₁ = C₂V₂ calculator covers it.

## How it is built

A plain static site with no framework and no build step for the shell (HemoVision Pro is the one tool with its own React build). A service worker keeps it working offline, and the site can be installed from the browser. It sends nothing to third parties: all computation happens on the user's device.

> A teaching tool. Critical calculations should always be double-checked against the protocol in use.
