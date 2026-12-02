# What makes a music artist successful?

Group project for Programming for Data Science 2026/27, Group 11.
Repository: https://github.com/pds-group11-2627/PDS_Project

We use a dataset of the 500 most streamed artists to see who they are, where they come from and what they have in common.

| Part | What it does | Notebook | Who |
|---|---|---|---|
| A | Cleaning, Q1–Q3 | [A_cleaning](notebooks/A_cleaning.ipynb) | |
| B | Q4–Q5 | [B_analysis](notebooks/B_analysis.ipynb) | |
| C | Wikipedia scraping and maps | [C_maps](notebooks/C_maps.ipynb) | |
| D | Data Science in Action | [D_action](notebooks/D_action.ipynb) | |

The final version is [Group11_PDS_2627.ipynb](Group11_PDS_2627.ipynb). The plan is in [docs](docs/Team_Plan.pdf).

```mermaid
graph LR
  R[data/raw] --> A[A cleaning] --> K[data/clean]
  K --> B[B analysis] --> F[Final notebook]
  K --> C[C maps] --> F
  K --> E[D action] --> F
  A --> F
```

## How to run it

1. `pip install -r requirements.txt`
2. Run the notebooks in order: A, then B, C and D
