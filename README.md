<div align="center">

# Optimization — Coursework

**Linear and integer programming exercises and reports solved with Python (PuLP), plus a theoretical study of the exterior penalty method for constrained nonlinear optimization.**

![Course](https://img.shields.io/badge/course-Optimizaci%C3%B3n-1B5FA8?style=flat-square)
![Academic Year](https://img.shields.io/badge/academic%20year-2023--2024-1B5FA8?style=flat-square)
![Python](https://img.shields.io/badge/python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![PuLP](https://img.shields.io/badge/PuLP-LP%2FMILP%20solver-informational?style=flat-square)
![LaTeX](https://img.shields.io/badge/typeset%20with-LaTeX%20(Tectonic)-008080?style=flat-square)

</div>

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Dependencies](#dependencies)

## Project Overview

This repository archives four graded deliverables ("entregas") from **Optimización**, a course of the GIDIA program at Universidad Complutense de Madrid (UCM), academic year 2023-2024. The coursework covers classic Operations Research topics: solving linear and integer linear programs (LP/ILP) with the Simplex method, the Two-Phase method, the Dual-Simplex method, and Branch & Bound (via an ILP solver), formulating a Traveling Salesman Problem as an integer program, and studying the **exterior penalty method** for transforming constrained nonlinear problems into a sequence of unconstrained ones.

Each deliverable pairs a Jupyter notebook (the actual PuLP code and its results) with a written report explaining the methodology, interpreting the results, and answering the accompanying theory questions. The four deliverables are:

1. **Entrega 1** — LP problems solved by hand using the graphical method. Preserved as the original scanned handwritten pages (no digital source exists).
2. **Entrega 2** — LP problems (Simplex, Two-Phase, Dual-Simplex) solved with PuLP, including sensitivity-analysis-style follow-up questions (shadow resources, changing an objective coefficient, adding a variable).
3. **Entrega 3** — Integer LP problems solved with PuLP, plus a from-scratch integer programming formulation of the Traveling Salesman Problem (the original hand-derived version is kept as a scanned appendix).
4. **Entrega 4** — A theoretical report on the exterior penalty method: its mathematical foundation, historical context, a worked example, and a real-world case study (rice production optimization).

The original written reports (Entregas 2, 3 and 4) were informal Word documents. As part of this reorganization they were **rewritten as proper academic reports in LaTeX and typeset with [Tectonic](https://tectonic-typesetting.github.io/)**: each now has a cover page, an abstract, a table of contents, numbered sections with cross-referenced tables/figures, and (for Entrega 4) a real numbered bibliography with clickable citations. The content, formulas, numbers, and figures are the same as the originals — only the presentation was elevated. The underlying PuLP code, notebooks, and numerical results are untouched.

## Features

- LP problems solved with the **Simplex** and **Two-Phase** methods (Entrega 2).
- Post-optimal / sensitivity analysis: identifying binding ("scarce") vs. non-binding ("free") resources, evaluating the purchase of extra resource units, and re-optimizing after a variable and constraint are added.
- A problem solved with the **Dual-Simplex** algorithm.
- Integer linear programs solved with PuLP's branch-and-bound integer solver (Entrega 3).
- A from-scratch integer programming formulation of the **Traveling Salesman Problem** (decision variables, objective, subtour/connectivity and domain constraints).
- Graphical (feasible-region) solutions plotted for every two-variable problem.
- A theoretical write-up of the **exterior penalty method**: the transformation of a constrained problem into an unconstrained one, a worked numerical example, and a literature case study.

## Repository Structure

```
.
├── notebooks/                     # Jupyter notebooks with the PuLP code (Entregas 2 and 3)
│   ├── entrega-2-programacion-lineal.ipynb
│   └── entrega-3-programacion-lineal-entera.ipynb
├── reports/                       # One folder per deliverable
│   ├── entrega-1/                 # Scanned handwritten graphical-method solutions (no digital source)
│   ├── entrega-2/                 # LaTeX source + compiled PDF + supporting figures
│   ├── entrega-3/                 # LaTeX source + compiled PDF + figures + scanned TSP annex
│   └── entrega-4/                 # LaTeX source + compiled PDF (exterior penalty method report)
└── requirements.txt                # Python dependencies for the notebooks
```

Each `reports/entrega-N/` folder contains the `.tex` source next to its compiled `.pdf`, so the report can be read directly or rebuilt from source.

## Installation

Clone the repository and install the Python dependency used by the notebooks:

```bash
git clone <repository-url>
cd UCM_OP
pip install -r requirements.txt
```

To rebuild the LaTeX reports you additionally need a TeX engine. This project was typeset with [Tectonic](https://tectonic-typesetting.github.io/), which downloads all required packages on demand:

```bash
brew install tectonic   # or see https://tectonic-typesetting.github.io/en-US/install.html
```

## Usage

**Run a notebook** (from the repository root):

```bash
jupyter notebook notebooks/entrega-2-programacion-lineal.ipynb
```

Each notebook is self-contained: it defines the LP/ILP models with PuLP, solves them, and prints the solution status, decision variables, and objective value.

**Rebuild a report** from its LaTeX source, e.g. Entrega 4:

```bash
cd reports/entrega-4
tectonic entrega-4-metodo-penalizacion-exterior.tex
```

## Dependencies

- [Python 3](https://www.python.org/) / [Jupyter](https://jupyter.org/)
- [PuLP](https://coin-or.github.io/pulp/) — LP/MILP modeling and solving (bundles the CBC solver)
- [Tectonic](https://tectonic-typesetting.github.io/) — self-contained LaTeX engine used to typeset the reports
