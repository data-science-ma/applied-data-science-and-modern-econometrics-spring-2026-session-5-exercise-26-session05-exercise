# Session 5 Exercise: Causation vs. Correlation

**Institution:** Europa-Universität Flensburg

**Session date:** Thursday, 21 May 2026

---

## Overview

In this exercise you work through the gender wage gap as a case study in causal reasoning. You will estimate a progression of three regression models, interpret each coefficient through a DAG, and practice structuring an analytical narrative in Quarto.

The exercise is completed inside **`exercise.qmd`**. Write your code in the provided chunks and your interpretations directly below each task. Aim for complete sentences.

---

## Repository contents

| File | Purpose |
|------|---------|
| `exercise.qmd` | The exercise — open this and work inside it |
| `data/morg-2014-emp.csv` | Raw CPS MORG data — already in the repo, no download needed |
| `Session-05-Exercise.Rproj` | RStudio project file — open this first |

---

## Data

`morg-2014-emp.csv` is a raw extract from the 2014 US Current Population Survey (CPS), Monthly Outgoing Rotation Group (MORG). The setup chunk in `exercise.qmd` cleans it for you — you do not need to modify it.

Key variables used after cleaning:

| Variable | Description |
|---|---|
| `wage` | Hourly wage (USD) = `earnwke / uhours` |
| `female` | 1 = female, 0 = male (derived from `sex`) |
| `age` | Age in years |
| `educ` | Educational attainment (`grade92`: 31–46) |
| `occ` | Occupation code (Census 2010, treated as factor) |

Original source: Békés & Kézdi (2021), *Data Analysis for Business, Economics, and Policy*, Cambridge University Press.
Full dataset documentation: <https://gabors-data-analysis.com/datasets/cps-earnings>

---

## How to work on this exercise

When you accept the assignment via GitHub Classroom, GitHub creates a personal copy of this repository under your account.

### Option A — Work locally (recommended)

1. Clone your repository to your computer
2. Open `Session-05-Exercise.Rproj` in RStudio
3. Open `exercise.qmd` and work through each task
4. Render to HTML: **Ctrl/Cmd + Shift + K** (or the Render button)
5. Commit and push your changes to GitHub

### Option B — Work in a Codespace

1. On your repository page, click **Code → Open with Codespaces → New codespace**
2. Wait for setup (~5 minutes the first time)
3. Open the project, render, commit, and push as above

---

## Required packages

```r
install.packages(c("tidyverse", "broom", "modelsummary", "patchwork"))
```

---

## Getting help

Post questions in the [course discussion space](https://github.com/data-science-ma/AdvancedDataScience26-Material/discussions). Helping each other is encouraged; sharing complete code solutions is not.
