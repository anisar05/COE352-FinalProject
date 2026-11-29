# Group 6 final-review checklist (integrated repository, November 29)

Course sources are the professor's announcement, the course-wide teams and proposals notes, the Group 6 proposal, and the syllabus. Canvas instructions are pending confirmation.

## Grading criteria

| Criterion | Weight | Report | Presentation and evidence |
|---|---:|---|---|
| Problem and significance | 10% | §1 | Slides 1–2. Unlabeled order-book events and the practical consequence of thin liquidity. |
| State of the art | 20% | §2 | Slides 3–4. PCA, PCP and variants organized by assumptions, with order-book applications and the rationale for retrospective PCP. |
| Group contributions | 50% | §§3–4, supported by §5 | Slides 5–10, 13–14. Distinguishes the NumPy reproduction and objective checks from the team's support-layout test, matched injection protocol, weighting and sensitivity studies, and isolated-block calculation. |
| Results and interpretation | 20% | §5, Tables 1–4 and Figures 1–8 | Slides 9–14. Synthetic recovery, real spectra, pooled row-score comparisons, and failure cases. |
| Future work | Required | §6 | Slide 15. Size-change features for weak withdrawals, stable PCP for dense variation, more data, and past-only evaluation. |

## Where to find the main checks

| Item | Report | Slides |
|---|---|---|
| Support layout (scattered vs block; idea: A. Nisar), separate from sign coherence | §5.1, Figure 2 | 9, 13 |
| Recovery, detection, and cost kept separate; rankings vs alerts | §§3, 6 | 15, 29 |
| Calibration split and fair inputs | §§3.1, 4.1 | 5, 7, 26 |
| Row scores, ties, and matched expected random AP | §3.6, Tables 1–2 | 7, 12, 14, 19 |
| Mahalanobis ties or leads in 8 of 13 settings | §5.3, Table 1, Figure 5 | 12 |
| Withdrawal designs and zero median precision@K in 28 primary comparisons | §5.4, Table 2, Figure 6 | 14 |
| Residual tolerance, objective accuracy, and recovery | §§3.5, 4.2, 5.1, Figure 1 | 8–10, 17–18, 24 |
| Clean-window spectra, rank cutoffs, and dense sparse component | §§3.2, 5.2, Figures 3–4 | 11 |
| Lambda and window length | §5.5, Table 3 | 13, 22–23 |
| Isolated 30-event cost crossover, coherent and random-sign tests | §§4.3, 5.5, Table 3, Figure 7 | 13, 21 |
| Mean paired depth-weight effects and median AP | §5.6, Table 4, Figure 8 | 14 |
| Retaining exact SVD and defining the standalone benchmark | §5.7 | 8, 25 |
| Unlabeled natural cases and proposal changes | §§5.7 and 6 | 15, 26–29 |

## Format and verification

- Report uses 11-point base type and one-inch margins. The full PDF is **11** pages (figures after the text). The text, equations, and four tables fit on **six body pages**, excluding figures and references. The supplied `pagecheck.tex` reproduces the count.
- **15 main slides**, an untimed divider, and **13 backup slides**. The external and embedded notes agree. The planned time is **13:40**, with **4:20 Krushna, 4:40 Arav, and 4:40 Arhaan**. These are tentative assignments and estimates.
- The presentation is scheduled for **December 7** with a **15-minute maximum** and all team members presenting. The announcement weights the presentation at 90% of the project grade and the report at 10%.
- Report bibliography is embedded in the editable LaTeX. It includes the published Yi et al. proceedings, the updated PCP and randomized SVD entries, and LOBSTER's attribution, reconstruction report, sample page, and format documentation.
- Earlier results and figures are those of computational commit `3618929`. The one added experiment is the support-layout section of the notebook. A full run in a new environment completed without errors and agreed with earlier numbers to round-off.
- Official repository: `anisar05/COE352-FinalProject`, branch `integration/group6-final`, not pushed.

## Before submission

- [ ] Confirm the exact report deadline on Canvas. The announcement specifies 4 p.m. on the last class day.
- [ ] Confirm submission formats, slide submission instructions, the figure/reference exemption and table-count interpretation, and any additional rubric or template.
- [ ] Confirm any applicable AI-use acknowledgment on Canvas. The syllabus requires each student to understand, verify, and explain the work they submit.
- [ ] Review publication: the history includes Arav's university email in commit metadata and progress notes, and derived LOBSTER figures.
- [ ] Obtain all three members' confirmation of individual contributions before filling the report placeholder.
- [ ] Confirm speaking assignments and run a timed rehearsal with transitions, slide changes, equations, and plot explanations.
