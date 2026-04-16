# Notebooks

## Purpose
Exploration, analysis, visualization, and learning. Notebooks are for understanding — production code lives in `src/`.

## Planned Notebooks

### Phase 1 — Probability Foundations
| Notebook | What it explores |
|----------|-----------------|
| `01_point_to_match_probability.ipynb` | How point win % translates to game/set/match probability |
| `02_variance_simulation.ipynb` | Simulating matches to see how often the underdog wins |
| `03_scoring_amplification.ipynb` | Visualizing how tennis scoring amplifies small skill edges |

### Phase 2 — Data Exploration
| Notebook | What it explores |
|----------|-----------------|
| `04_data_overview.ipynb` | Explore Sackmann dataset: coverage, completeness, quirks |
| `05_surface_analysis.ipynb` | How player stats differ across surfaces |
| `06_feature_stability.ipynb` | Which stats are stable (predictive) vs noisy (random) |

### Phase 3 — Modeling
| Notebook | What it explores |
|----------|-----------------|
| `07_elo_development.ipynb` | Build and tune Elo system interactively |
| `08_elo_backtest.ipynb` | Walk-forward backtest of Elo predictions |
| `09_logistic_regression.ipynb` | Feature selection and model fitting |
| `10_model_comparison.ipynb` | Compare Elo vs logistic regression vs XGBoost |

### Phase 4-5 — Market and Decision
| Notebook | What it explores |
|----------|-----------------|
| `11_odds_analysis.ipynb` | Explore historical odds data, market efficiency |
| `12_edge_backtest.ipynb` | Simulate betting with model edges on historical data |
| `13_bankroll_simulation.ipynb` | Monte Carlo simulation of bankroll over time with Kelly sizing |

## Naming Convention
- Prefix with number for order: `01_`, `02_`, etc.
- Use descriptive names: `07_elo_development.ipynb` not `model_v2_final.ipynb`
- One notebook per concept — don't cram everything into one file

## Things to Watch Out For
- **Notebooks are for exploration, not production**: When code matures from a notebook into something reusable, move it to `src/`. Don't leave critical logic buried in a notebook.
- **Restart and run all**: Before trusting any notebook result, restart the kernel and run all cells top to bottom. Out-of-order execution causes phantom results.
- **Don't commit large outputs**: Clear cell outputs before committing if they contain large tables or images. Exception: key visualizations you want to reference later.
- **Version your findings**: Add a markdown cell at the top of each notebook summarizing what you learned. Future you will thank past you.
