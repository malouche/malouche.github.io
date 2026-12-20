---
date: "2026-12-20T00:00:00Z"
external_link: "https://biol601-revision.netlify.app/"
image:
  caption: "The home screen of the BIOL 601 revision app, with the practice sheet, the timed test and the two games."
  focal_point: Smart
  preview_only: false
summary: "A revision app for the final exam of BIOL 601, Advanced Biostatistics, at Qatar University (Fall 2026). It holds the practice sheet of 120 items in seven modules, a timed test with a score, two games, flashcards, the formula sheet and the cheat sheet. There is no account, and progress stays on the student's own phone or laptop."
tags:
- statistics-teaching
- statistics
- biostatistics
- regression
- teaching
- education
- revision
- flashcards
- quizzes
- web-app
- current
- biol601
title: "BIOL 601 Revision — Advanced Biostatistics"
---

A revision web app for the final exam of BIOL 601, Advanced Biostatistics, the doctoral course in biostatistics at Qatar University. It was written for the Fall 2026 final, which covers both parts of the course, and it puts the revision material in one place that opens on a phone or a laptop.

## What the app does

The centre of the app is the practice sheet: 120 items in seven modules, written in the three formats of the exam (multiple choice, true or false, fill the blanks). Each item has its own screen and a hint for the student who is stuck. The answer and its explanation appear once the item has been tried.

The seven modules follow the course.

- P1, basics: data structure, descriptive statistics, missing values, plots, normality, t-tests, the Wilcoxon test, Type I and Type II errors.
- P2, ANOVA and post hoc tests: ANOVA with a block, its assumptions, Tukey, LSD, Kruskal–Wallis, compact letter displays.
- P3, correlation: Pearson and Spearman, missing values, a correlation matrix, the effect of an outlier.
- P4, linear regression: every number of `summary()`, confidence and prediction intervals, the diagnostic checks, a repair with logarithms, adding a group.
- P5, logistic regression: odds and odds ratios, probabilities, `summary(glm)`, separation, ROC and AUC.
- P6, count models: Poisson regression, rate ratios, the offset, overdispersion, the negative binomial model, zeros, DHARMa.
- P7, across all modules: what each R call does and which method answers which question.

Around the sheet there are several ways to test oneself. The timed test draws items at random for 30 minutes to 2 h 30, or runs the mock final, with or without hints, and gives a score at the end. Two games use the same material. One is a trivia round against the clock with three jokers (50/50, call a friend, swap the question). The other is Doubling Time, in which twelve questions are each worth twice the one before, paid in degrees of freedom, and one wrong answer ends the climb.

The reference material is in the app as well: flashcards for every module (the vocabulary, the formulas, the R calls and how to read a result), a printable formula sheet, a cheat sheet of the formulas to apply, the output to read and the mistakes to avoid, and an extra sheet of 54 items with written answers and exercises in RStudio. A two-week plan orders the revision in six sessions followed by the mock final.

## Technical notes

The app is a static site deployed on Netlify. It asks for no account, and what a student has done (items checked, last test score) is kept in the browser of the device on which the app is used.
