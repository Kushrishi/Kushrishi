<a href="https://kushrishi.com/"><img src="assets/banner.jpg" alt="Kush Rishi. Medical imaging, biomedical signals, measurement. Open research software for medical images and physiological signals, tested for how far each reading can be trusted. Beside it, 20 seconds of a real fingertip pulse signal from PhysioNet with the slow breathing shift drawn in orange." width="100%"></a>

I build open research software for medical images and physiological signals, and test how far each measurement can be trusted. These are independent projects, done in my own time and separate from my job. By day I work on satellite navigation as a GNSS Analyst at Xona Space Systems. I studied geomatics engineering at the University of Calgary.

[Website](https://kushrishi.com/) · [CV](https://kushrishi.com/cv) · [LinkedIn](https://www.linkedin.com/in/kushrishi/) · [ORCID 0009-0005-5799-1268](https://orcid.org/0009-0005-5799-1268)

## Medical measurement

Three open studies of medical images and physiological signals, each asking how far the result can be trusted.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/truemargin"><img src="assets/card-truemargin.jpg" alt="TrueMargin: When several ways of aligning two scans agree, is the alignment right?" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/truemargin">TrueMargin</a></b> · medical imaging<br>
A study of whether disagreement between several registrations (ways of aligning two scans) shows where the alignment is wrong, tested first where the true error is known and then on real lung, abdomen and liver CT landmarks. On 29 lung CT pairs, disagreement between registrations ranked landmark error in every case. A simpler round-trip check did as well with elastix (median correlation 0.67 against 0.61), but not with uniGradICON (0.66 against 0.51). It also ranked error on abdominal and liver CT and on 2,700 expert-placed DIR-Lab landmarks; of two methods published in 2026, it ranked error far better than one and slightly trailed the other.<br>
<a href="https://github.com/Kushrishi/truemargin">Code and records</a> · <a href="https://kushrishi.com/notes/how-far-to-trust-an-alignment">Interactive explainer</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/breathlens"><img src="assets/card-breathlens.jpg" alt="BreathLens: Can a fingertip pulse sensor measure breathing rate and show its work?" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/breathlens">BreathLens</a></b> · biomedical signals<br>
Open software that estimates breathing rate from a pulse oximeter signal, shows which signal features each reading came from, and gives each reading a 90% range. Its 90% range held the true rate 87.2% and 88.7% of the time in two held-out tests on ventilated patients, but only 73.3% for 292 patients breathing on their own, short of the pre-set 85% target. A range rebuilt around the neural network then held 87.6% for 67 adults at rest in a fresh dataset, at under half the width.<br>
<a href="https://kushrishi.com/breathe">Try it with your phone camera</a> · <a href="https://github.com/Kushrishi/breathlens/blob/main/docs/benchmark.md">Benchmark and limits</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/capsule-review-public"><img src="assets/card-capsule-review-public.jpg" alt="Capsule Review: Can a model pick which capsule-camera images a reviewer should see first?" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/capsule-review">Capsule Review</a></b> · medical imaging<br>
An offline viewer for capsule endoscopy videos, plus a study of whether a model can choose a shorter set of images without missing bleeding. In two locked tests with room for 10% of the images, model picks were not shown to reach more bleeding runs than even spacing (49.4% against 50.6%, then 77.2% against 67.3% with p = 0.0625). A separate gut-position model, trained only on exams from Germany, placed 97.7% of images correctly at two US hospitals, though 10 of 100 exams had large misses.<br>
<a href="https://github.com/Kushrishi/capsule-review-public">Code and study</a> · <a href="https://github.com/Kushrishi/capsule-review-public/blob/main/docs/USER_GUIDE.md">User guide with generated images</a></p>
</td>
<td width="50%" valign="top">
<p><b>How I work</b></p>
<ul>
<li>I write down the question and the comparison before I see the results, and mark anything decided afterwards as post hoc.</li>
<li>I report the number as measured, including results that are unclear or go against the idea.</li>
<li>Each project ships something you can run: a viewer, a report or a browser demo.</li>
<li>I use AI coding assistants to help write and fix code, improve the documentation and suggest ideas; the commit history shows where, I decide which changes are kept, and I am responsible for every result.</li>
<li>Every public number traces back to the file that produced it (<a href="https://kushrishi.com/trust">how far to trust a number</a>).</li>
</ul>
<p><a href="https://kushrishi.com/">More on kushrishi.com</a></p>
</td>
</tr>
</table>

## Engineering tools

Two engineering tools: one checks what a model update changed, the other speeds up vision code without changing its output.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/prediction-diff"><img src="assets/card-prediction-diff.jpg" alt="Prediction Diff: When a model update leaves accuracy unchanged, which answers changed anyway?" width="100%"></a>
<p><b><a href="https://kushrishi.com/research/prediction-diff">Prediction Diff</a></b> · model evaluation<br>
A tool that compares two versions of a classifier case by case, in the browser, on the command line or in CI, and finds the groups of cases that got worse. When Google updated Gemini 1.5 Flash, its accuracy on 1,000 medical exam questions moved by 1.2 points, yet 226 answers changed and 88 right answers became wrong. On 1,089 other medical questions it lost 8.5 points, while six reruns with no update changed none of 6,000 answers.<br>
<a href="https://kushrishi.com/examples/prediction-diff/">Try it in your browser</a> · <a href="https://kushrishi.com/examples/mrf/report.html">Example report</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Kushrishi/navigation-replay"><img src="assets/card-navigation-replay.jpg" alt="Navigation &amp; Replay: Can image preparation for a vision model run faster without changing a single output?" width="100%"></a>
<p><b><a href="https://kushrishi.com/projects/navigation-replay">Navigation &amp; Replay</a></b> · navigation and vision<br>
A C++ and Python tool that replays recorded camera data through a model to check that a code change keeps every output the same, plus a browser route-planning simulator. The new code cut image preparation time by 80.1% on a public driving recording and by 58.2% on 300 skin-lesion images, over 40 randomized pairs of runs each, and the model outputs were bit-for-bit identical in every run.<br>
<a href="https://github.com/Kushrishi/navigation-replay">Code and benchmark</a> · <a href="https://kushrishi.github.io/navigation-replay/">Route planner demo</a></p>
</td>
</tr>
</table>
