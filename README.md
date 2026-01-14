# CVaR-DDDAS-VRPTW

Risk-aware, learning-augmented optimization for the Capacitated Vehicle Routing Problem with Time Windows (CVRPTW) under persistent travel-time uncertainty.  
This repository contains: (i) a Jupyter notebook implementing the full pipeline (OR-Tools → ALNS → RL (Mean/CVaR) → trajectory simulation with Hawkes-like memory → DDDAS replanning metrics), (ii) generated CSV outputs, and (iii) a Supplementary Material folder with figures and LaTeX tables.

## Repository structure

├── notebooks/
│ └── paper_pipeline.ipynb
├── data/
│ ├── orders/
│ │ └── New_orders_simul.xlsx
│ ├── time_and_distance_matrices/
│ │ ├── day_1/
│ │ ├── day_2/
│ │ ├── day_3/
├── supp/
│ ├── dddas_metrics_days1-3.tex
│ ├── dddas_metrics_day2.tex
│ ├── dddas_metrics_day3.tex
│ ├── Fig1_cvar_vs_branching_day1.png
│ ├── Fig1_cvar_vs_branching_day2.png
│ ├── Fig1_cvar_vs_branching_day3.png
│ ├── Fig2_distance_vs_cvar_day1.png
│ ├── Fig2_distance_vs_cvar_day2.png
│ ├── Fig2_distance_vs_cvar_day3.png
│ ├── Fig3_learning_curves_day1.png
│ ├── Fig3_learning_curves_day2.png
│ ├── Fig3_learning_curves_day3.png
│ ├── Fig5_dddas_fixed_vs_triggered_day2.png
│ ├── Fig5_dddas_fixed_vs_triggered_day3.png
│ ├── Fig6_ablation_table_day1.tex
│ ├── Fig6_ablation_table_day2.tex
│ ├── Fig6_ablation_table_day3.tex
│ ├── FigDDDAS_AUC_bar_day1.png
│ ├── FigDDDAS_AUC_bar_day2.png
│ ├── FigDDDAS_AUC_bar_day3.png
│ ├── FigDDDAS_replan_concentration_day1.png
│ ├── FigDDDAS_replan_concentration_day2.png
│ ├── FigDDDAS_replan_concentration_day3.png
│ ├── FigDDDAS_trigger_quality_day1.png
│ ├── FigDDDAS_trigger_quality_day2.png
│ └── FigDDDAS_trigger_quality_day3.png
└── LICENSE



## What the notebook does (high-level)

- Loads multi-day Athens last-mile routing data
- Solves VRPTW using OR-Tools (deterministic baseline)
- Improves solutions with ALNS (classical + RL-controlled variants)
- Evaluates stochastic tardiness risk using Monte Carlo simulation
- Adds persistent disruptions via a self-exciting (Hawkes-style) memory signal (OMI)
- Runs a DDDAS loop comparing:
  - fixed-interval replanning
  - memory-triggered replanning
- Exports figures and CSV summaries (Days 1–3) and LaTeX tables for the paper/supplement

## Requirements

- Python 3.10+ recommended
- Key packages: `numpy`, `pandas`, `matplotlib`, `torch`, `ortools`, `openpyxl`

Example installation:
```bash
pip install numpy pandas matplotlib torch ortools openpyxl
Reproducibility

Random seeds are set in the notebook. Results may still vary slightly depending on hardware and package versions.




