# Kush Rishi

I’m a GNSS Analyst at Xona Space Systems. I studied Geomatics Engineering at the University of Calgary. My independent projects ask how far a measurement can be trusted, in medical images, breathing signals, positions and model outputs. I’m seeking a thesis-based MSc in biomedical engineering starting September 2027.

[Portfolio](https://kushrishi.com/) · [Academic CV](https://kushrishi.com/cv) · [LinkedIn](https://www.linkedin.com/in/kushrishi/)

## Independent research

**[Capsule Review](https://kushrishi.com/research/capsule-review)** — I built a local viewer for annotating capsule-endoscopy sequences and moving a review between workspaces. At a 10% image budget, the score-based policy reached fewer blood-positive annotation runs on average than uniform sampling. That comparison covers six examinations with positive runs. Clinical benefit has not been studied. [Generated-image walkthrough](https://github.com/Kushrishi/capsule-review-public/blob/main/docs/SUPERVISOR_DEMO.md) · [Code and evaluation](https://github.com/Kushrishi/capsule-review-public)

**[TrueMargin](https://kushrishi.com/research/truemargin)** — I tested whether agreement between image registrations predicted known spatial error. Among 1,500 locations sampled across ten controlled anatomies, 39 had little disagreement but high error. The external landmark study is unfinished. [Methods and records](https://github.com/Kushrishi/truemargin)

**[BreathLens Modulation Lab](https://github.com/Kushrishi/breathlens)** — I built an offline tool that traces a breathing-rate estimate from pulse-sensor signals back to the three channels behind it, and shows when and why the estimate was withheld. [Try the example](https://kushrishi.com/examples/breathlens/modulation-lab.html) · [Release 0.1.0rc2](https://github.com/Kushrishi/breathlens/releases/tag/v0.1.0rc2)

## Engineering tools

**[Prediction Diff](https://github.com/Kushrishi/model-regression-forensics)** compares two sets of classifier predictions case by case. The [Banking77 report](https://kushrishi.com/examples/mrf/report.html) shows eight changes in 1,969 cases. Three corrected errors, three introduced errors and two switched between incorrect labels. Overall accuracy stayed the same.

**[Navigation & Replay](https://github.com/Kushrishi/autonomy-simulation-lab)** lets you [plan a route in the browser](https://kushrishi.github.io/autonomy-simulation-lab/) or replay a recording with a separate native tool. In [three paired trials on one Linux host](https://kushrishi.com/projects/autonomy-simulation-lab), a change to image preprocessing reduced median whole-process time by 8.97% with identical model outputs.
