# Kush Rishi

I'm a GNSS Analyst at Xona and a Geomatics Engineering graduate from the University of Calgary, where I graduated with distinction. My independent work focuses on biomedical imaging: reviewing capsule-endoscopy sequences and studying spatial error in image registration.

Views are my own and do not necessarily reflect those of my employer.

[Website](https://kushrishi.com) · [CV](https://kushrishi.com/cv) · [LinkedIn](https://www.linkedin.com/in/kushrishi/)

## Current focus: Capsule Review

Local software for reviewing capsule-endoscopy image sequences. A reviewer can inspect proposed frame selections and omitted images, add notes, bookmarks and intervals, and save a portable project for handoff.

**Software:** active development. The next milestone is whole-examination portable workflow qualification.

**Research:** the locked frame-selection study is complete. At a 10% selected-image budget, mean annotation-run recall was 49.35% for score-per-bin selection and 50.62% for uniform sampling across six exams with positive runs. Uniform sampling performed better at the primary budget. Annotation runs are sequences of positive dataset labels, not expert-adjudicated lesions; clinical efficacy is unproven.

[Code](https://github.com/Kushrishi/capsule-review-public) · [Run the demo](https://github.com/Kushrishi/capsule-review-public/blob/main/docs/SUPERVISOR_DEMO.md) · [Research summary](https://github.com/Kushrishi/capsule-review-public/blob/main/docs/RESEARCH_COLLABORATION_BRIEF.md)

## Image-registration study: TrueMargin

A controlled study of whether disagreement between image registrations helps identify alignment error. Across 30 synthetic-deformation cases and ten anatomies, median anatomy-level Spearman correlation was 0.6841 for registration spread and 0.7203 for a forward-and-back consistency check. Spread did not outperform the simpler comparison, and some alignments agreed despite being wrong.

The controlled studies are complete and the software is maintained. External landmark validation remains deferred while retained pilot evidence is reconciled; no external accuracy result or clinical validity is claimed.

[Code](https://github.com/Kushrishi/truemargin) · [Technical report](https://github.com/Kushrishi/truemargin/blob/main/docs/technical_report.md)

## Supporting engineering work

### Model Regression Forensics

Turn saved classifier predictions into a local HTML comparison report. Inspect changed cases and check declared release requirements. The comparison utility is in maintenance and the accompanying localization study is complete.

[Open sample report](https://kushrishi.com/examples/mrf/report.html) · [Code](https://github.com/Kushrishi/model-regression-forensics) · [Run the example](https://github.com/Kushrishi/model-regression-forensics/blob/main/docs/deployment-comparison.md)

### Autonomy Simulation Lab

An educational browser simulator for planning and localization, with a separate C++/Python tool for replaying recordings and comparing inference outputs. Both are in maintenance. The native tool still lacks a packaged release and independent first-use validation.

[Browser demo](https://kushrishi.github.io/autonomy-simulation-lab/) · [Code](https://github.com/Kushrishi/autonomy-simulation-lab)
