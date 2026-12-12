---
# Wowchemy stock `about` widget — rendered by
# layouts/partials/widgets/about.html (the redesigned hero).

widget: about
headless: true
weight: 5
active: true

eyebrow: "Professor of Statistics · Qatar University"
heading: "Dhafer Malouche"
lede: "Professor of Statistics at Qatar University. I build **Bayesian-network** and **meta-analytic** models for biomedical and public-health data, and I turn them into **R packages** and **interactive apps** that make statistical reasoning reproducible and teachable."

location: "Doha, Qatar"

# Tag chips shown under the lede — research topics, not countries.
topics:
  - "Bayesian networks & graphical models"
  - "Biomedical & public-health statistics"
  - "Chronic-pain & oncology modeling"
  - "Survey methodology & data quality"
  - "Reproducible data science (R · Python)"
  - "R packages & interactive apps"

cta_primary:
  label: "View research"
  url: "#publications"
cta_secondary:
  label: "Google Scholar ↗"
  url: "https://scholar.google.com/citations?user=LcucwHsAAAAJ&hl=en"
cta_tertiary:
  label: "ORCID ↗"
  url: "https://orcid.org/0000-0002-0494-7141"

# Counts as of December 2026 (CV / Google Scholar). The apps count is the
# number of entries tagged `current` under content/Apps (25 on 12 December 2026).
stats:
  - number: "25+"
    label: "Years in academia"
  - number: "70+"
    label: "Publications"
  - number: "25"
    label: "Dashboards, apps & R packages"

# Highlighted publication CTA. Leave `url` unset so the partial resolves the
# most recent item under content/publication/ automatically (by date), including
# accepted-but-not-yet-published papers (`link_disabled: true`); the card then
# links to the entry page and shows "Accepted · venue · year".
# Set `url` / `title` / `sublabel` here only to pin a specific paper.
latest_paper_button:
  label: "Featured paper"

# Direct shortcuts to the teaching apps and dashboards — rendered as a button
# under the stats grid in the hero. Each `url` is the deployed Netlify app
# itself, so the button takes the visitor straight to the working tool.
app_buttons_title: "Try the apps, dashboards & R packages"
app_buttons:
  - label: "Titrewell"
    sublabel: "Lab calculators in English and Arabic"
    url: "https://titrewell.netlify.app/"
  - label: "STAT 481 Revision"
    sublabel: "Multivariate analysis — offline revision"
    url: "https://stat481-revision.netlify.app/"
  - label: "STAT 312 Revision"
    sublabel: "Stochastic processes — offline revision"
    url: "https://stat312-revision.netlify.app/"
  - label: "StatTables"
    sublabel: "Distribution tables"
    url: "https://melodious-seahorse-9e2173.netlify.app/"
  - label: "StatTests"
    sublabel: "Hypothesis tests"
    url: "https://stat-tests-malouche.netlify.app/"
  - label: "StatRegress"
    sublabel: "Linear regression"
    url: "https://statregress.netlify.app/"
  - label: "StatCI"
    sublabel: "Confidence intervals"
    url: "https://stat-ci.netlify.app/"
  - label: "StatPower"
    sublabel: "Power & sample size"
    url: "https://statpower-malouche.netlify.app/"
  - label: "StatCorr"
    sublabel: "Correlation workbench"
    url: "https://stat-corr-755.netlify.app/"
  - label: "StatPCA"
    sublabel: "Principal component analysis"
    url: "https://stat-pca.netlify.app/"
  - label: "StatANOVA"
    sublabel: "One-way ANOVA & Tukey HSD"
    url: "https://stat-anova.netlify.app/"
  - label: "NASH-CBC"
    sublabel: "NASH × CBC companion dashboard"
    url: "https://nash-cbc-dashboard.netlify.app/"
  - label: "Municipales 2026"
    sublabel: "French municipal elections"
    url: "https://municipales-france-2026.netlify.app/"
  - label: "Electoral Climate 2027"
    sublabel: "Polls, attention and social tension"
    url: "https://fr2027-electoral-climate.netlify.app/"
  - label: "MS & PD Networks"
    sublabel: "Directional symptom dependencies"
    url: "https://ms-pd-bayesian-dashboard.netlify.app/"
  - label: "fr2027 (R package)"
    sublabel: "French 2027 election: polls and scenarios"
    url: "https://malouche.github.io/fr2027/"
  - label: "edubn (R package)"
    sublabel: "Bayesian networks for equity in education"
    url: "https://malouche.github.io/edubn/"
---
