# Statistical Analysis of Pass/Fail Rates — FCFM (2016–2023)

A statistical study of **pass and fail rates** at the Faculty of
Physical-Mathematical Sciences (**FCFM, BUAP**), covering **2016–2023**
(excluding the four semesters most affected by the COVID-19 pandemic).

The work analyzes **5,000+ academic records** provided by the Faculty's Academic
Secretary to evaluate academic performance across the Physics and Applied
Physics degrees, and to provide **evidence-based input for the revision of the
2016 study plan**.

## What it does

- Computes **failure rates and average grades** per subject and per academic
  period.
- Runs statistical tests to evaluate significant differences and trends:
  - **dispersion analysis**, and
  - **Mann–Kendall trend tests** over time.
- Detects **bimodal grade distributions** (a signal of grading inconsistency
  between instructors) and **correlations between subjects**.

## Key findings

- **Classical Mechanics I** and **Differential Calculus** show the **highest
  failure rates** in the curriculum.
- Several subjects (Classical Mechanics II, Mathematical Methods in the Physical
  Sciences, Foundations of Mathematics, Linear Algebra / Advanced Linear Algebra)
  emerge as consistent bottlenecks.
- Some subjects show **bimodal grade distributions**, suggesting grading biases
  between instructors.
- Inter-subject correlations were identified, supporting concrete,
  **evidence-based recommendations for the 2016 curricular reform**.

## Report

The full methodology, statistical tests, tables and figures are in the technical
report (written in LaTeX):

- [`report/statistical_analysis_pass_fail_rates.pdf`](report/statistical_analysis_pass_fail_rates.pdf)
- LaTeX source: [`report/statistical_analysis_pass_fail_rates.tex`](report/statistical_analysis_pass_fail_rates.tex)

## Data privacy

This study uses **sensitive institutional records about real students**. The raw
data is therefore **not published** in this repository. Aggregated results and
figures are included in the report. See [`data/README.md`](data/README.md).

## Tech stack

Python · Pandas · NumPy · SciPy · Mann–Kendall trend test · LaTeX

## Context

Originally developed as a social-service project for the FCFM, BUAP, and prepared
here as a portfolio case study in applied statistics for education.

## License

Released under the [MIT License](LICENSE).
