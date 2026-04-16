# Models

## Purpose
Convert player features and matchup data into calibrated win probabilities.

## Model Progression

### Tier 1: Surface-Specific Elo (BUILD FIRST)

**What it is**: A rating system where players gain/lose points based on match results. Higher-rated player is predicted to win.

**Implementation plan**:
1. Initialize all players at Elo 1500
2. After each match, update both players:
   - Winner gains K points (scaled by upset magnitude)
   - Loser loses same amount
3. Maintain SEPARATE Elo ratings per surface (Hard, Clay, Grass)
4. Add recency decay: older matches influence the rating less

**Key parameters to tune**:
| Parameter | What it does | Starting value |
|-----------|-------------|----------------|
| K-factor | How much each match moves the rating | 32 (adjust down for stability) |
| Surface weight | How much surface-specific rating matters vs overall | 0.7 surface / 0.3 overall |
| Recency decay | How fast old results fade | Half-life of ~1 year |
| New player handling | Rating for unrated players | Start at 1500 or use ranking-based seed |

**Win probability from Elo**:
```
P(A wins) = 1 / (1 + 10^((Elo_B - Elo_A) / 400))
```

### Tier 2: Logistic Regression

**When to build**: After Elo is working and backtested.

**Features to include**:
- Elo difference (surface-specific)
- Serve stats differential
- Return stats differential
- Recent form differential
- Surface win % differential

**Why logistic regression**:
- Output is naturally a probability (0-1)
- Coefficients are interpretable (you can see what drives predictions)
- Fast to train, easy to validate
- Good baseline before more complex models

### Tier 3: XGBoost

**When to build**: Only if logistic regression leaves clear room for improvement.

**Additional considerations**:
- Can capture non-linear relationships and feature interactions
- Requires more careful hyperparameter tuning
- Higher risk of overfitting on tennis data (limited sample size)
- Use cross-validation aggressively

### NOT building (and why)
- **Neural networks**: Not enough data. ATP Top 100 produces ~2000-3000 matches/year. NNs need orders of magnitude more.
- **Reinforcement learning for predictions**: Adds complexity without clear benefit at this stage.

## Evaluation Metrics

| Metric | What it measures | Target |
|--------|-----------------|--------|
| Accuracy | % correct predictions | >60% (hard to beat in tennis) |
| Log loss | Calibration quality | Lower is better, compare across models |
| Calibration curve | When you say 70%, does it win ~70%? | Diagonal line = perfect calibration |
| Brier score | Combined accuracy + calibration | Lower is better |
| AUC-ROC | Discrimination ability | >0.65 is decent for tennis |

## Next Steps
1. Implement basic Elo system (no surface split first — get the pipeline working)
2. Add surface-specific Elo
3. Backtest Elo on 3+ years of historical data
4. If Elo performance is solid, build logistic regression on top
5. Compare Tier 2 vs Tier 1 on out-of-sample data
6. Only move to Tier 3 if Tier 2 shows clear limitations

## Things to Watch Out For
- **Overfitting is the enemy**: Tennis datasets are small. A model that memorizes historical patterns but can't generalize is worthless. Always evaluate on data the model has never seen.
- **Walk-forward validation only**: Never use random train/test splits for time-series data. Train on past, test on future. Always.
- **Calibration > accuracy**: A model that's 62% accurate but well-calibrated (probabilities match reality) is more valuable for betting than a model that's 65% accurate but poorly calibrated.
- **Elo cold-start problem**: New players or players returning from injury have unreliable Elo. Flag low-confidence predictions.
- **Surface sample sizes**: A player may have 100 hard court matches but only 15 on grass. The grass Elo is much less reliable. Consider blending with overall Elo when surface samples are small.
- **Score-based features are tempting but tricky**: Using set scores or game scores as model inputs feels natural but introduces noise. Start without them.
- **Don't chase accuracy gains of 0.5%**: Small improvements in metrics often don't translate to real betting edge. Focus on calibration and robustness.
