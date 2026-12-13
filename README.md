# Explainable Credit Risk Classification Using ID3

Final Year Project, BSc Computer Science.

## Aim

To develop and evaluate an explainable credit risk classification tool that
predicts whether a loan applicant is likely to repay and justifies each
decision with clear rules, using a decision tree algorithm (ID3) implemented
from first principles.

## Project structure

- `data/` – the dataset
- `src/` – ID3 implementation
- `tests/` – automated tests (pytest)
- `notebooks/` – data exploration
- `app/` – explanation tool for credit analysts
- `docs/` – diagrams and design notes

## Setup

Requires Python 3.12 or newer.

    pip install pandas numpy matplotlib scikit-learn pytest jupyter streamlit

## Data

South German Credit (UPDATE), UCI Machine Learning Repository, 2020.
https://doi.org/10.24432/C5QG88. Licensed under CC BY 4.0.
Corrected version of the Statlog German Credit data (Grömping, 2019).