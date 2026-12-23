# OSCC stem-like cell state-transition model

Python code for a four-state phenotype-transition (Markov) model of stem-like cell dynamics in
oral squamous cell carcinoma, together with the scripts used to extract the values it is built
from. It accompanies a manuscript in preparation, which is not part of this repository.

The model uses the four marker states of Vipparthi et al. (2022), defined by CD24 and ALDH on
CD44-positive cells:

| index | name | CD24 | ALDH |
|---|---|---|---|
| 0 | Red | low | high |
| 1 | Orange | low | low |
| 2 | Green | high | high |
| 3 | Blue | high | low |

Composition evolves as a daily map, `p(t+1) = p(t) @ A`, where `A` is the published row-stochastic
transition matrix (rows = source state) with an optional de-differentiation flux ε added from the
CD24-high states back to the CD24-low states.

## Files

| file | what it does |
|---|---|
| `oscc_model.py` | The model: builds and checks transition matrices, adds the de-differentiation flux (`augment`), computes stationary distributions and time courses, solves for the ε that matches an observed steady state (`required_eps`), and applies cisplatin conditioning. A second version (`build_v2`) adds state-dependent proliferation and CD24/stemness suppression |
| `oscc_model_parameters.json` | Parameter set: transition matrices per cell line, observed compositions, cisplatin sub-matrices and related values, each read from the published figures |
| `test_oscc_model.py` | Verification suite (56 checks) |
| `extract_values.py` | Re-extracts the numerical values from the source PDFs: printed values from the text layer, digitised values from figure pixels, and derived values recomputed from printed inputs |
| `md2pdf.py` | Helper that renders a Markdown manuscript to PDF with ReportLab |

## Running it

```bash
pip install -r requirements.txt
python3 test_oscc_model.py        # expects 56/56 passed
```

The model and its tests need only NumPy. `extract_values.py` needs the source PDFs, which are
not redistributed here; download them from the publishers and run:

```bash
python3 extract_values.py --vipparthi Vipparthi2022.pdf --vipparthi-suppl mmc1.pdf \
    --poleszczuk poleszczuk.pdf --poleszczuk-s1 pcbi.1004025.s001.pdf --out results/
```

Only `--vipparthi` and `--poleszczuk` are required. The supplements enable the denominator
correction and the mutation-rate family.

## Notes

- Every rate is per day. The published matrices were read from figure arrowheads, so edge
  direction is the fragile part; `check_matrix` reports each row's sum and its deficit from one.
- `augment` offers two routings for the de-differentiation flux: `"mirror"` (the default:
  Green → Red and Blue → Orange) and `"to_red"` (both CD24-high states → Red). The fitted ε
  depends on the choice.
- One published cisplatin row sums to 0.91. The deficit is kept explicit (`row_deficit`) rather
  than silently renormalised; pass `renormalize=True` to force it.

## Sources

- Vipparthi K. et al., 2022. Emergence of hybrid states of stem-like cancer cells correlates with
  poor prognosis in oral cancer. *iScience* 25, 104317. https://doi.org/10.1016/j.isci.2022.104317
- Poleszczuk J., Hahnfeldt P., Enderling H., 2015. Evolution and phenotypic selection of cancer
  stem cells. *PLOS Computational Biology* 11, e1004025. https://doi.org/10.1371/journal.pcbi.1004025

## Related

- Code and extracted data together: https://github.com/choonyeefan/oscc-csc-reconciliation
- Archival deposit of the data and code (Mendeley Data): Wong, G.R., Choon, Y.F., Choon, Y.W., 2026.
  Extracted values, digitisation records and Markov model for a re-analysis of cancer stem cell
  fractions in oral squamous cell carcinoma. Mendeley Data, v1. https://doi.org/10.17632/bfckyn6b4f.1

## Licence

MIT, see [`LICENSE`](LICENSE).
