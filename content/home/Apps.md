---
# An instance of the Portfolio widget.
# Documentation: https://wowchemy.com/docs/page-builder/
widget: portfolio

# This file represents a page section.
headless: true
active: true
# Order that this section appears on the page.
weight: 40

title: Apps
subtitle: "Teaching and research applications and R packages, built as worked examples of how data and statistics are used in academic work."

content:
  # Page type to display. E.g. project.
  page_type: Apps

  # Default filter index (e.g. 0 corresponds to the first `filter_button` instance below).
  filter_default: 0

  # Filter toolbar.
  # The "All" filter is bound to the `current` tag so the default landing view
  # shows only the actively maintained apps. Deprecated apps are tagged
  # `archive` and reached via the dedicated "Archive Apps" button.
  filter_button:
  - name: All
    tag: current
  - name: Statistics teaching
    tag: statistics-teaching
  - name: Laboratory tools
    tag: laboratory-tools
  - name: Biomedical dashboards
    tag: biomedical-dashboards
  - name: Elections and public data
    tag: elections-public-data
  - name: R packages
    tag: r-package
  - name: Archive Apps
    tag: archive

design:
  # Choose how many columns the section has. Valid values: '1' or '2'.
  columns: '2'

  # Toggle between the various page layout types.
  #   1 = List
  #   2 = Compact
  #   3 = Card
  #   5 = Showcase
  view: 3

  # For Showcase view, flip alternate rows?
  flip_alt_rows: false
---
