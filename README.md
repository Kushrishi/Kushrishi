<a href="https://kushrishi.com/"><img src="assets/banner.jpg" alt="Kush Rishi. How far can a measurement be trusted? GNSS Analyst at Xona Space Systems, Geomatics Engineering at the University of Calgary." width="100%"></a>

I’m a GNSS Analyst at Xona Space Systems. I studied Geomatics Engineering at the University of Calgary. My independent projects ask how far a measurement can be trusted, in medical images, breathing signals, positions and model outputs.

[Portfolio](https://kushrishi.com/) · [Academic CV](https://kushrishi.com/cv) · [LinkedIn](https://www.linkedin.com/in/kushrishi/) · [ORCID 0009-0005-5799-1268](https://orcid.org/0009-0005-5799-1268)

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/capsule-review-public"><img src="assets/card-capsule-review-public.jpg" alt="Capsule Review: Can a model pick which capsule-camera images a reviewer should see first?" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/capsule-review">Capsule Review</a></b> · independent research<br>
An offline viewer for capsule endoscopy videos, plus a study of whether a model can choose a shorter set of images without missing bleeding. With room for 10% of the images, picking by model score reached 49% of bleeding episodes and evenly spaced picks reached 51%. Six examinations cannot separate the two.<br>
<a href="https://github.com/Kushrishi/capsule-review-public">Code and evaluation</a> · <a href="https://github.com/Kushrishi/capsule-review-public/blob/main/docs/SUPERVISOR_DEMO.md">Generated-image walkthrough</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/truemargin"><img src="assets/card-truemargin.jpg" alt="TrueMargin: When several ways of aligning two scans agree, is the alignment right?" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/truemargin">TrueMargin</a></b> · independent research<br>
A study of whether disagreement between image alignments shows where an alignment is wrong, tested first where the true error is known and then on real lung CT landmarks. On real lung CT scans with a stronger registration, disagreement ranked landmark error in every case (median correlation 0.61), but no better than a simpler round-trip check. With known warps, the alignments sometimes agreed and were still far off.<br>
<a href="https://github.com/Kushrishi/truemargin">Methods and records</a> · <a href="https://github.com/Kushrishi/truemargin/blob/main/docs/technical_report.md">Technical report</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/breathlens"><img src="assets/card-breathlens.jpg" alt="BreathLens: Breathing rate from a fingertip pulse sensor, with the reason behind each reading." width="100%"></a>
<p><b><a href="https://kushrishi.com/research/breathlens">BreathLens</a></b> · independent research<br>
Open software that estimates breathing rate from a pulse oximeter signal and shows which of three signal features each reading came from, or why it was held back. On 35 surgical recordings it never saw during development, the median error was 1.9 breaths per minute, with a reading in every window.<br>
<a href="https://kushrishi.com/examples/breathlens/modulation-lab.html">Try the example</a> · <a href="https://github.com/Kushrishi/breathlens/blob/main/docs/benchmark.md">Benchmark and limits</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/model-regression-forensics"><img src="assets/card-model-regression-forensics.jpg" alt="Prediction Diff: When a model update leaves accuracy unchanged, which answers changed anyway?" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/prediction-diff">Prediction Diff</a></b> · engineering tool<br>
A command-line tool that compares two versions of a classifier case by case and writes a report anyone can open in a browser. After compressing a banking-intent model, accuracy stayed at 88.07%, yet 8 of 1,969 answers changed: 3 fixed, 3 newly wrong and 2 swapped one wrong label for another.<br>
<a href="https://kushrishi.com/examples/mrf/report.html">Open the example report</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/autonomy-simulation-lab"><img src="assets/card-autonomy-simulation-lab.jpg" alt="Navigation &amp; Replay: Faster image processing for recorded driving data, checked to give identical results." width="100%"></a>
<p><b><a href="https://kushrishi.com/projects/navigation-replay">Navigation &amp; Replay</a></b> · engineering tool<br>
A browser route-planning simulator and a C++/Python tool that replays recorded camera data to check that a code change keeps every model output the same. On a public KITTI driving recording, the current code cut image preparation time by 80% across 40 randomised runs, with model outputs bit-for-bit identical in every run.<br>
<a href="https://kushrishi.github.io/autonomy-simulation-lab/">Live demo</a> · <a href="https://kushrishi.com/projects/navigation-replay">Write-up</a></p>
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
