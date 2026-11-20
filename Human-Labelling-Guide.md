# Human Labelling Guide (writer A/B second labeller)

Why: every defect label in the [Writer Role A/B Results](Writer-Role-AB-Results) was made by one labeller (the model that ran the study). A second, independent labeller on a sample tells how far those labels can be trusted. This page is the procedure for both sides. The tool is one HTML file that opens in any browser, needs no server or network, and keeps progress in the browser.

## What the labeller does (about 2 to 3 hours, can be split over several sittings)

1. Open `human_labeller.html` (double-click it, or drag it into a browser window). Type your name or initials at the top.
2. The workload is 29 short reports (293 units). Pick a report with the numbered buttons. The left pane lists the **findings**: every one is true, and "Gap" entries say what the source does not state.
3. Read the report one unit at a time. A unit is one sentence, bullet or table row (greyed question lines are only the label of a finding and are not judged; if a section repeats an earlier one word for word, mark the repeated copy F1). Judge it **only against the findings**, never against what you know about the topic.
4. Click **OK** or **Defect**. For a defect choose a type and a severity, and add a short note if the reason is not obvious. A unit with two problems is still one defect: choose the worse.
5. When every unit of a report is marked, tick **Report finished** and go to the next.
6. At the end of every sitting press **Save labels file** and keep the file. To continue later in a different browser, use **Load a saved file**.
7. Send the final `labels_<name>.json` file back. Do not discuss the reports with anyone before sending it. You are not told which model or setting wrote a report, on purpose.

Defect types (also inside the tool): C1 not supported by the findings; C2 wrong citation number; C3 overstated or hedge dropped; C4 mismatched comparison; C5 contradiction or false gap; S2 padding or opinion; F1 format or meta wording; OTHER. Severity: 3 misleading (a reader acting on it would be wrong), 2 weakens trust or needs rework, 1 minor. Rules of thumb: restating a finding in other words is OK; quoting a finding word for word is OK; praise or evaluation words ("robust", "compelling", "critical") that no finding contains are S2; a stated limitation presented as an open question is C5.

## What the first labeller does

1. Build the tool and the sample: `python eval/writer_ab/make_labeller.py` (stratified, seeded: two reports per model and arm, plus every report with a severity 3 label; ids hidden behind H01 to H29). It writes `human_labeller.html`, `human_units.json` and the private `human_map.json` under `eval/writer_ab/out/`.
2. Label the same units into `out/mine_units.json` **before** opening the human file. Done 2026-10-26 for all 29 reports.
3. Compare: `python eval/writer_ab/human_compare.py labels_<name>.json`. It prints unit agreement, Cohen's kappa, defect rate per model and arm under each labeller, and the units they disagree on.
4. Discuss disagreements only after both sets are final, and record the outcome here.

## Decision rule (fixed before the human file exists)

* Kappa 0.6 or higher on units: the first labeller's labels stand; report kappa and the per-arm rates under both labellers.
* Kappa between 0.4 and 0.6: relabel the disagreeing units with a third reader and report both versions of the table.
* Kappa below 0.4: the defect rates are provisional; relabel the sample by two people and re-score.
* Whatever the kappa, a severity 3 label that the second labeller does not share is reviewed by both.

A second person who can also read the biomedical and statistics wording is preferable to a second model. A model second labeller (a different family from the writers) remains a cheaper consistency check on all 150 reports, not a replacement.
