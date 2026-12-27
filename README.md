# flexpydcm-tutorials

English | [日本語](README.ja.md)

Tutorial notebooks for [flexpydcm](https://github.com/takuizum/flexpydcm), a Python library for
diagnostic classification models (DCM; also called cognitive diagnosis models, CDM). Each notebook
explains every step and every result of one kind of analysis. They run on Google Colab without
installing anything locally: the first code cell installs flexpydcm. On GitHub the notebooks show
their results without running them.

## Tutorials

By kind of analysis. Tutorials 0 to 2 follow one test from the responses to the reported mastery
profiles, but each notebook runs on its own.

| Tutorial | What it covers | Data | Open |
|---|---|---|---|
| [0. Quickstart](notebooks/00_quickstart.ipynb) | Reading the responses and the Q-matrix, fitting a G-DINA model, item parameters and item probabilities, the distribution of the attributes, mastery probabilities of each respondent | ECPE grammar section: 2922 examinees, 28 items, 3 attributes (Templin & Hoffman, 2013; bundled with flexpydcm) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/00_quickstart.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/00_quickstart.ja.ipynb) |
| [1. Choosing an item model](notebooks/01_item_models.ipynb) | DINA, DINO, A-CDM, LLM, RRUM and G-DINA; AIC / BIC and likelihood ratio tests; item-level Wald and likelihood ratio tests of reduced models, and where the Wald test breaks down; a different model per item; $M_2$, RMSEA2 and SRMSR; item and item-pair fit | ECPE (as in tutorial 0) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/01_item_models.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/01_item_models.ja.ipynb) |
| [2. Classifying respondents](notebooks/02_classification.ipynb) | The posterior over attribute patterns; EAP, MAP and MLE; mastery profiles; classification accuracy and consistency, by pattern and by test length; new respondents and missing answers; person fit ($l_z$, appropriateness tests) | ECPE (as in tutorial 0) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/02_classification.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/02_classification.ja.ipynb) |
| [3. The distribution of the attributes](notebooks/03_structural_models.ipynb) | The saturated model and why it is not identified with eight attributes; independent, log-linear and higher-order models compared; what the choice changes in prevalences, item parameters and classification; an attribute hierarchy and how to count its parameters | Fraction subtraction: 536 students, 20 items, 8 attributes (Tatsuoka, 1990; bundled); ECPE | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/03_structural_models.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/03_structural_models.ja.ipynb) |
| [4. Checking the Q-matrix](notebooks/04_q_matrix_validation.ipynb) | Identifiability conditions; empirical validation by PVAF, the stepwise Wald method and the Hull method, and how far they agree; refitting with the suggested Q-matrix; a simulation with known errors; refinement without a model | ECPE, fraction subtraction, simulated data | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/04_q_matrix_validation.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/04_q_matrix_validation.ja.ipynb) |
| [5. Estimating the Q-matrix from the responses](notebooks/05_q_matrix_estimation.ipynb) | The number of attributes (parallel analysis, model comparison); Q-matrix estimation from factor loadings, by variational Bayes (DINA) and by penalised likelihood; aligning with a reference Q-matrix; what the estimates look like on real data | Simulated data (DINA, 3 attributes, 20 items, 2000 persons); ECPE | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/05_q_matrix_estimation.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/05_q_matrix_estimation.ja.ipynb) |
| [6. Comparing groups and DIF](notebooks/06_multigroup_dif.ipynb) | Multiple-group models (a distribution of the attributes per group); comparing attribute prevalences; DIF by the Wald and likelihood ratio tests; group-specific item parameters; what the comparison owes to the anchor items; scoring by group | TIMSS 2011 grade 4 mathematics, Austria: 1010 students, 47 items, boys and girls (`data.timss11.G4.AUT.part` from the R package CDM) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/06_multigroup_dif.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/06_multigroup_dif.ja.ipynb) |
| [7. Variational Bayes](notebooks/07_variational_bayes.ipynb) | What variational Bayes estimates (conjugate priors, mean-field approximation, ELBO); posterior means and standard deviations; comparison with maximum likelihood; small samples and boundary estimates; sensitivity to the priors; model comparison with the ELBO; scoring | ECPE and subsamples of it | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/07_variational_bayes.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/07_variational_bayes.ja.ipynb) |
| [8. Classifying without a model (small samples)](notebooks/08_nonparametric.ipynb) | NPC and GNPC: ideal responses, Hamming and weighted Hamming distance, ties and seeds; comparison with EM in small samples on real and simulated data, and when the nonparametric methods fail | ECPE, fraction subtraction, simulated data (DINA, A-CDM) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/08_nonparametric.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/08_nonparametric.ja.ipynb) |
| [9. Longitudinal data](notebooks/09_longitudinal.ipynb) | The hidden Markov DCM: learning and forgetting between time points; independent, homogeneous and no-forgetting transitions compared; why changes should not be counted from separate classifications; measurement invariance and leaked items; missed time points | Simulated data (15 items, 3 attributes, 3 time points, 1000 students) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/09_longitudinal.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/09_longitudinal.ja.ipynb) |
| [10. Multiple-choice items](notebooks/10_multiple_choice.ipynb) | An option-level Q-matrix and the MC-DINA model; what the chosen option adds to right or wrong; finding mistakes in the coding of the options; small samples with variational Bayes and MC-NPC; wrong options without codes | Simulated data (12 items with 4 options, 3 attributes) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/10_multiple_choice.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/10_multiple_choice.ja.ipynb) |
| [11. Standard errors, tests and intervals](notebooks/11_inference.ipynb) | Several fits in one table; Wald tests of hypotheses about the parameters; the Lagrange multiplier test; profile likelihood intervals; a small sample and the bootstrap | ECPE and a subsample of it | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/11_inference.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/11_inference.ja.ipynb) |
| [12. Screening for DIF when several items have it](notebooks/12_dif_screening.ipynb) | What DIF in many items does to the comparison of groups; three schemes of choosing the anchors; effect sizes; the Mantel–Haenszel method with purification | Simulated data (18 items, 3 attributes, two groups of 1000) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/12_dif_screening.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/12_dif_screening.ja.ipynb) |
| [13. Figures and tables for a report](notebooks/13_plots_and_tables.ipynb) | `flexpydcm.plotting`: items, attributes, examinees, fit, the Q-matrix, precision and change over time, with how to read each figure | ECPE, simulated data | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/13_plots_and_tables.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/13_plots_and_tables.ja.ipynb) |
| [14. Bayesian estimation by Gibbs sampling](notebooks/14_bayesian_gibbs.ipynb) | Sampling from the posterior of a G-DINA model; checking convergence; comparison with EM and variational Bayes in a small sample; probabilities of statements | 500 examinees of the ECPE data | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/14_bayesian_gibbs.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/14_bayesian_gibbs.ja.ipynb) |

## Case studies

One data set, analysed from beginning to end. A case study explains the methods briefly and spends its words on the
decisions; the tutorials have the details.

| Case study | What it covers | Data | Open |
|---|---|---|---|
| [A grammar test, from the Q-matrix to the report](notebooks/ecpe.ipynb) | Checking the Q-matrix; choosing the item model and an attribute hierarchy together; absolute fit and item pairs; classification accuracy and what it allows to report; a report for the group and for one examinee; how far the results depend on the decisions | ECPE (as in tutorial 0) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/ecpe.ipynb) [日本語](https://colab.research.google.com/github/takuizum/flexpydcm-tutorials/blob/main/notebooks/ecpe.ja.ipynb) |

## Notes

- The notebooks install the newest flexpydcm on PyPI and use only features of that release.
- The ECPE and fraction subtraction data come with flexpydcm (`flexpydcm.datasets`), so most
  notebooks download nothing. Tutorial 6 downloads the TIMSS data from the CRAN mirror of the R
  package CDM and reads them with [rdata](https://pypi.org/project/rdata/), which its first cell
  installs. Those data are not distributed with flexpydcm or with this repository.
- Where a notebook uses simulated data, it says so, and the seed is fixed. flexpydcm has no longitudinal data
  and no multiple-choice data with coded options, so tutorials 9 and 10 use simulated data only.
- The notebooks report what the analyses show, including where a method does not work well on
  these data.
- Each notebook takes a minute or two on Colab's CPU, part of it compiling the models the first
  time they are fitted.
- The [README of flexpydcm](https://github.com/takuizum/flexpydcm#readme) lists every feature and
  how each was checked against R. The references are at the end of each notebook.

## Changing a notebook

The notebooks come in pairs, `X.ipynb` and `X.ja.ipynb`, with the same code (comments aside), and
are committed with their outputs. After changing one, run both languages again and check them:

```bash
uv run jupyter nbconvert --to notebook --execute --inplace notebooks/X.ipynb notebooks/X.ja.ipynb
uv run ruff check . && uv run ruff format --check .
uv run pytest -m "not slow"          # pairs, Colab links, stored outputs
uv run pytest -m slow -k "runs and X" # runs the code of one notebook
```

`uv` installs the newest flexpydcm on PyPI, as Colab does (`uv.lock` is not committed). To try the
notebooks against the development version of flexpydcm:

```bash
uv run --with "flexpydcm @ git+https://github.com/takuizum/flexpydcm@develop" pytest -m slow -k X
```

A notebook that needs a feature not yet released waits on a branch until the flexpydcm release.

### On a real Colab VM

Colab ships its own Python, pandas, numpy and JAX, and they differ from a local environment, so
a notebook that runs locally can still fail there. Before merging a change to the code of a
notebook, and before a flexpydcm release, run the notebooks on Colab itself with the
[Colab CLI](https://pypi.org/project/google-colab-cli/):

```bash
uv tool install google-colab-cli
colab sessions                         # signs in with a Google account the first time
scripts/run_on_colab.sh X              # one notebook; without arguments, all of them
```

The script rents a CPU VM, runs each notebook in a fresh kernel and releases the VM. To check the
notebooks against a flexpydcm that is not on PyPI yet, set `FLEXPYDCM` (see the script).

## License

MIT. The data sets belong to their authors; see the references in each notebook.
