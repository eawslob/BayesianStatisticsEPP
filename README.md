# BayesianStatisticsEPP
Exercises for the two-day workshop on Bayesian statistics for the EPP Postgraduate School.

## Getting started

1. Click **Code > Download ZIP** on this page and unzip the file.
   Keep the folder structure as it is: `data/` must stay next to `exercises/`.
2. Open RStudio and set the working directory to the `exercises/` folder,
   for example with `setwd("path/to/BayesianStatisticsEPP-main/exercises")`,
   or in RStudio via *Session > Set Working Directory > Choose Directory*.
3. Open the practical for the day in your browser and copy the code into
   your own R script as you go. The code loads the data from `../data/`.

Before the workshop, work through `installation/installation_instructions.html`
(R, RStudio, brms and a working C++ toolchain, plus a short test).

## Contents

| File | Use |
|---|---|
| `exercises/day1_practical_student.html` | Day 1 practical: Bayesian foundations and familiar analyses |
| `exercises/day1_practical_solution.html` | Day 1 practical with solutions |
| `exercises/day2_practical_student.html` | Day 2 practical: moderation, multilevel models, your own data and reporting |
| `exercises/day2_practical_solution.html` | Day 2 practical with solutions |
| `data/pw_participants.csv` | One row per participant (N = 160) |
| `data/pw_trials.csv` | One row per participant per trial (160 × 44) |
| `installation/installation_instructions.html` | Set-up instructions and a short test (do this before the workshop) |

## Data
The files in `data/` are cleaned versions of the open data from:

Pittig, A., & Wong, A. H. K. (2021). Incentive-based, instructed, and social
observational extinction of avoidance: Fear-opposite actions and their
influence on fear extinction. *Behaviour Research and Therapy, 137*, 103797.
https://doi.org/10.1016/j.brat.2020.103797

Original data: https://osf.io/7en2h/, licensed under CC BY 4.0
(https://creativecommons.org/licenses/by/4.0/). We changed them: we merged
the raw files, renamed the variables, and added the phase labels and
summary scores. This repository's GPL-3.0 licence covers the workshop
materials only. The data stay under CC BY 4.0.
