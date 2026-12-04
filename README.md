# Cancer Detection with Logistic Regression: Gradient Descent versus Newton's Method

AI1110 Calculus final project.

## Layout

| Folder | Contents |
|---|---|
| `report/` | LaTeX sources (`main.tex`), sections, bibliography and the figures the report includes |
| `experiments/` | `experiments.ipynb`, the notebook behind all numbers and figures |
| `results/` | Report PDF, executed notebook as HTML, printed output, PNG figures |

## Results

| Measurements | Condition number κ | Gradient descent steps | Newton steps | Final loss (Newton) |
|---|---:|---:|---:|---:|
| Original | 3,866,656 | 10,000 (cap reached) | 9 | 0.1261 |
| Standardized | 22.06 | 2,478 | 7 | 0.1024 |

Standardized model on the 114 test tumors:

| Threshold | Accuracy | Sensitivity | Specificity |
|---:|---:|---:|---:|
| 0.50 | 99.1% | 97.6% | 100.0% |
| 0.25 | 94.7% | 97.6% | 93.1% |
| 0.10 | 90.4% | 100.0% | 84.7% |

![Convergence](results/figures/figure1_convergence.png)
![Contours](results/figures/figure2_contours.png)
![Step-size stability](results/figures/step_size_stability.png)

## Reproduce

```sh
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cd experiments
jupyter nbconvert --to notebook --execute --inplace experiments.ipynb
```

The notebook writes the PDF figures to `report/figures/`. The files in `results/` are a saved snapshot. `AI1110_Report.pdf` is the 3 December build (10 pages). `AI1110_Report_rebuilt.pdf` was compiled from `report/` with Tectonic 0.17.0 (11 pages: the online references include URLs, and the title date is the build date).

## Build the report

Compile from inside `report/`, for example `cd report && latexmk -pdf main.tex`. For Overleaf, upload the contents of `report/` so that `main.tex` sits at the project root.

To compile without changing the original, run `cd /report && tectonic main.tex && mv main.pdf ../results/AI1110_Report_rebuilt.pdf && open ../results/AI1110_Report_rebuilt.pdf`
