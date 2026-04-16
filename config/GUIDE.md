# Configuration

## Purpose
Central place for all tunable parameters. No magic numbers scattered in code.

## Config Files to Create

### `surfaces.json`
```json
{
  "surfaces": ["Hard", "Clay", "Grass"],
  "indoor_outdoor": ["Indoor", "Outdoor"]
}
```

### `tournaments.json`
Tournament tiers and their characteristics:
- Grand Slams: Best of 5 sets (men), biggest sample, highest motivation
- Masters 1000: Best of 3, strong fields
- ATP 500: Best of 3, moderate fields
- ATP 250: Best of 3, weaker fields, less data

### `model_params.json`
```json
{
  "elo": {
    "k_factor": 32,
    "initial_rating": 1500,
    "surface_weight": 0.7,
    "recency_half_life_days": 365
  },
  "thresholds": {
    "min_edge_pct": 0.03,
    "min_odds": 1.30,
    "min_surface_matches": 10
  }
}
```

### `bankroll.json`
```json
{
  "kelly_fraction": 0.5,
  "max_single_bet_pct": 0.03,
  "max_daily_exposure_pct": 0.10,
  "stop_loss_drawdown_pct": 0.20
}
```

### `data_sources.json`
URLs, API keys (reference only — actual keys in `.env`), refresh schedules.

## Things to Watch Out For
- **Config is not code**: If you change a threshold, you should only need to edit a config file, not hunt through Python files.
- **Document every parameter**: Add a comment or companion doc explaining what each parameter does and its valid range.
- **Version your configs**: When you tune parameters, save the old config with a note about why you changed it. Config changes affect backtest results.
- **Don't over-configure early**: Start with hardcoded defaults, extract to config when you find yourself tuning something repeatedly.
