# 📊 Statistics Learning Repository

---

## Overview

I'm working towards data science and data analyst roles. Statistics is a core skill for data roles, and this repository documents how I'm building a solid, practical foundation.

[JB Statistics](https://www.jbstatistics.com/) (Dr. Jeremy Balka) is the resource I kept coming back to. He connects concepts together in a way that makes the bigger picture click. The problem was I had no way to test what I actually retained, and I'd waste time hunting through videos for specific timestamps.

This repository solves that. It's a structured system for working through his curriculum with built-in knowledge checks at every stage.

---

## Why This Structure

I've found that I learn best in four stages:

1. **Understand the concept:** watch the video, read the notes
2. **Test conceptual knowledge:** quiz myself on definitions and theory
3. **Apply it computationally:** solve problems on paper, then validate in code
4. **Tie it all together:** work through a real scenario from start to finish

This isn't a new idea, it's just the approach that has consistently worked for me.

Every chapter follows this 3-layer system:

| Layer | Purpose | Action |
|-------|---------|--------|
| 🧠 **Conceptual Quiz** | Test theory & definitions | Answer interactively in the notebook |
| ✏️ **Hand Calculations** | Build numerical skills | Solve on paper, then validate in the notebook |
| 📈 **Case Study** | Apply to real-world data | Code, visualize, and interpret results |

The notebooks are not tutorials. They're tests. If you need to compute variance, figure out how. Google it. The theory comes from the videos and notes; the notebook is where you prove you can actually use it.

---

## Learning Workflow

```
1. 🎬  Watch the JB Statistics video
2. 📖  Review the notes summary
3. 🧠  Attempt the conceptual quiz in the notebook
4. ✏️  Solve calculation problems on paper
5. 💻  Validate answers in the notebook
6. 📈  Run the case study
7. 🔍  Interpret results like a statistician
```

---

## Chapters

| # | Chapter | Status |
|---|---------|--------|
| 1 | [Discrete Probability Distributions](https://www.jbstatistics.com/category/discrete-probability-distributions/) | 🔄 In Progress |
| 2 | [Continuous Random Variables & Continuous Probability Distributions](https://www.jbstatistics.com/category/continuous-random-variables-continuous-probability-distributions/) | ⏳ Upcoming |
| 3 | [Using Tables to Find Areas and Percentiles](https://www.jbstatistics.com/category/using-tables-to-find-areas-percentiles/) | ⏳ Upcoming |
| 4 | [Sampling Distributions](https://www.jbstatistics.com/category/sampling-distributions/) | ⏳ Upcoming |
| 5 | [Confidence Intervals](https://www.jbstatistics.com/category/confidence-intervals/) | ⏳ Upcoming |
| 6 | [Hypothesis Testing](https://www.jbstatistics.com/category/hypothesis-testing/) | ⏳ Upcoming |
| 7 | [Inference for Two Means](https://www.jbstatistics.com/category/inference-for-two-means/) | ⏳ Upcoming |
| 8 | [Inference for Proportions](https://www.jbstatistics.com/category/inference-for-proportions/) | ⏳ Upcoming |
| 9 | [Chi-square Tests](https://www.jbstatistics.com/category/chi-square-tests/) | ⏳ Upcoming |
| 10 | [Variances](https://www.jbstatistics.com/category/variances/) | ⏳ Upcoming |
| 11 | [ANOVA](https://www.jbstatistics.com/category/anova/) | ⏳ Upcoming |
| 12 | [Regression](https://www.jbstatistics.com/category/regression/) | ⏳ Upcoming |

---

## Repository Structure

> First 3 chapters shown. All chapters follow the same pattern.

```
statistics-learning/
│
├── chapter-01-discrete-probability-distributions/
│   ├── notes/
│   └── notebooks/
│       ├── test_yourself.ipynb
│       └── my_solutions.ipynb
│
├── chapter-02-continuous-random-variables/
│   ├── notes/
│   └── notebooks/
│       ├── test_yourself.ipynb
│       └── my_solutions.ipynb
│
├── chapter-03-using-tables-areas-percentiles/
│   ├── notes/
│   └── notebooks/
│       ├── test_yourself.ipynb
│       └── my_solutions.ipynb
│
└── README.md
```

Each chapter has two notebooks. `test_yourself.ipynb` contains the questions only — work through it yourself before looking at anything else. `my_solutions.ipynb` is my completed work.

> ⚠️ My solutions are not guaranteed to be correct. Calculations and computations can be verified through Python, but written explanations and graphs have not been formally validated. Use them as a reference, not a source of truth.

---

## Setup

```bash
git clone https://github.com/your-username/statistics-learning.git
cd statistics-learning
pip install numpy pandas matplotlib scipy
jupyter notebook
```

---

## Tools

Python, NumPy, Pandas, Matplotlib, SciPy, Jupyter Notebook

---

## Acknowledgment

This repo wouldn't exist without **[Dr. Jeremy Balka (JB Statistics)](https://www.jbstatistics.com/)**.

He doesn't waste your time, he uses real data, and he connects concepts in a way that school rarely does. His pace respects that you're there to think.

This is my attempt to finally understand statistics properly. Not just to pass a test, but to actually use it as a data analyst.
