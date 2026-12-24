# PrognosisMeta

[![ci](https://github.com/mahmood726-cyber/prognostic-meta/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/mahmood726-cyber/prognostic-meta/actions/workflows/ci.yml) [![codeql](https://github.com/mahmood726-cyber/prognostic-meta/actions/workflows/codeql.yml/badge.svg?branch=master)](https://github.com/mahmood726-cyber/prognostic-meta/actions/workflows/codeql.yml) [![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![python: 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)

Can a browser-based application implement publication-quality prognostic meta-analysis methods validated against R metafor? We developed PrognosisMeta, a JavaScript application implementing eight tau-squared estimators, eight publication bias methods, six selection models, Bayesian MCMC with Turner priors, dose-response analysis with eight functional forms, and diagnostic test accuracy including bivariate SROC. The engine pools hazard ratios, odds ratios, risk ratios, and C-statistics using inverse-variance random-effects models with Hartung-Knapp-Sidik-Jonkman adjustment and prediction intervals on appropriate transformed scales. Validation against R metafor across three datasets matched in 28 of 30 comparisons for pooled HR estimates, 95% CI bounds, tau-squared, and heterogeneity statistics including I-squared and Cochran Q. On one dataset, Sidik-Jonkman and Empirical Bayes tau-squared differed from metafor by 0.0036 and 0.0173; the other six agreed. The application is a zero-installation platform for prognostic evidence synthesis with full R code export for reproducibility. However, the limitation of client-side computation means very large analyses exceeding 500 studies may encounter browser memory constraints.

**Live dashboard:** <https://mahmood726-cyber.github.io/prognostic-meta/>

## Run

Open `index.html` (or `index.html`) in any modern browser. No build step.

For local development:

```bash
python -m http.server 8000
# then open http://localhost:8000/
```

## Test

```bash
python -m pytest -q
```

The suite under `tests/` includes 1 test file(s).

## Repo layout

| Path | Purpose |
|---|---|
| `index.html` | the dashboard (main artifact) |
| `index.html` | landing page |
| `tests/` | pytest tests |
| `e156-submission/` | E156 micro-paper bundle |
| `E156-PROTOCOL.md` | project metadata (E156 entry #140) |

## License

See `LICENSE` (MIT).
