<a href="https://kushrishi.com/"><img src="assets/banner.jpg" alt="Kush Rishi. How far can a measurement be trusted? GNSS Analyst at Xona Space Systems, Geomatics Engineering at the University of Calgary." width="100%"></a>

I’m a GNSS Analyst at Xona Space Systems. I studied Geomatics Engineering at the University of Calgary. My independent projects ask how far a measurement can be trusted, in medical images, breathing signals, positions and model outputs.

[Portfolio](https://kushrishi.com/) · [Academic CV](https://kushrishi.com/cv) · [LinkedIn](https://www.linkedin.com/in/kushrishi/) · [ORCID 0009-0005-5799-1268](https://orcid.org/0009-0005-5799-1268)

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/capsule-review-public"><img src="assets/card-capsule-review-public.jpg" alt="Capsule Review: a local viewer for capsule-endoscopy sequences" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/capsule-review">Capsule Review</a></b> · independent research<br>
A local viewer for reviewing capsule-endoscopy images, and a pre-specified study of whether a model should choose which images to review. At a 10% image budget, model-chosen and evenly spaced images reached 49.35% and 50.62% of blood-annotated runs across six examinations; six can’t tell them apart. Clinical benefit has not been studied.<br>
<a href="https://github.com/Kushrishi/capsule-review-public">Code and evaluation</a> · <a href="https://github.com/Kushrishi/capsule-review-public/blob/main/docs/SUPERVISOR_DEMO.md">Generated-image walkthrough</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/truemargin"><img src="assets/card-truemargin.jpg" alt="TrueMargin: does disagreement between image registrations show where a registration is wrong?" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/truemargin">TrueMargin</a></b> · independent research<br>
Tests whether disagreement between image registrations shows where an alignment is wrong. It does, moderately: on prostate MRI with known error and on 35 lung-CT cases with real landmarks (median rank correlation 0.32), but no better than a simpler consistency check, and its error radii are too wide to use yet.<br>
<a href="https://github.com/Kushrishi/truemargin">Methods and records</a> · <a href="https://github.com/Kushrishi/truemargin/blob/main/docs/technical_report.md">Technical report</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/breathlens"><img src="assets/card-breathlens.jpg" alt="BreathLens: trace a breathing-rate estimate back to its three channels" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/breathlens">BreathLens</a></b> · independent research<br>
Estimates breathing rate from a fingertip pulse signal and shows the three breathing signals behind each estimate, including when and why one was withheld. On 64-second windows its hybrid estimator had median per-record errors of 0.51, 1.83 and 1.88 breaths/min on CapnoBase, BIDMC and VitalDB; only VitalDB is a clean held-out test.<br>
<a href="https://kushrishi.com/examples/breathlens/modulation-lab.html">Try the example</a> · <a href="https://github.com/Kushrishi/breathlens/blob/main/docs/benchmark.md">Benchmark and limits</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/model-regression-forensics"><img src="assets/card-model-regression-forensics.jpg" alt="Prediction Diff: which test cases change when you replace one classifier with another" width="100%"></a>
<p><b><a href="https://github.com/Kushrishi/model-regression-forensics">Prediction Diff</a></b> · engineering tool<br>
Compares two sets of classifier predictions case by case and checks each release limit with simultaneous confidence intervals. In the Banking77 report, eight of 1,969 predictions changed while accuracy stayed the same, and none of the 77 per-intent limits could be confirmed with 7 to 37 cases each.<br>
<a href="https://kushrishi.com/examples/mrf/report.html">Open the example report</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/autonomy-simulation-lab"><img src="assets/card-autonomy-simulation-lab.jpg" alt="Navigation and Replay: browser route planning and native recording replay" width="100%"></a>
<p><b><a href="https://github.com/Kushrishi/autonomy-simulation-lab">Navigation &amp; Replay</a></b> · engineering tool<br>
Plan a route in the browser, or replay a recording with a separate native tool. On a 108-frame KITTI recording, 40 randomized pairs show bit-exact preprocessing changes cutting preprocessing by 80.1% (95% CI 78.8 to 80.8) and whole-process time by 13.0% (10.3 to 15.1).<br>
<a href="https://kushrishi.github.io/autonomy-simulation-lab/">Live demo</a> · <a href="https://kushrishi.com/projects/autonomy-simulation-lab">Write-up</a></p>
</td>
<td width="50%" valign="top">
<p><b>How I work</b></p>
<ul>
<li>Pre-specify the question and the comparison, and label anything chosen afterwards as post hoc.</li>
<li>Report the number as measured, including when it is inconclusive or negative.</li>
<li>Ship something a reader can run offline: a viewer, a report or a demo.</li>
<li>Keep every public figure traceable to the file that produced it.</li>
</ul>
<p><a href="https://kushrishi.com/">More on kushrishi.com</a></p>
</td>
</tr>
</table>
