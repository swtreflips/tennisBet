# Feature Engineering

## Purpose
Transform raw match data into meaningful features that predict match outcomes.

## Feature Categories

### Tier 1 — Core Features (Build First)
These are the most predictive and stable features in tennis.

| Feature | How to Calculate | Notes |
|---------|-----------------|-------|
| Serve points won % | Points won on serve / total serve points | Split by 1st and 2nd serve |
| Return points won % | Points won on return / total return points | Inverse of opponent's serve % |
| Hold % | Service games won / total service games | High-level serve strength |
| Break rate | Return games won / total return games | High-level return strength |
| Surface-specific versions | All above, filtered by Hard/Clay/Grass | CRITICAL — don't mix surfaces |

### Tier 2 — Form and Context (Build Second)
| Feature | How to Calculate | Notes |
|---------|-----------------|-------|
| Recent form (last 10) | Win % over last 10 matches | Weight recent matches more |
| Recent form (surface) | Win % on current surface, last 6 months | More relevant than overall form |
| Matches played (14 days) | Count of matches in last 2 weeks | Fatigue proxy |
| Days since last match | Calendar days | Fresh vs rusty |
| Tournament level performance | Win % at this tournament tier | Some players show up more at Slams |

### Tier 3 — Advanced Features (Phase 6)
| Feature | How to Calculate | Notes |
|---------|-----------------|-------|
| Fatigue score | Weighted combination of recent match load | Account for 5-setters and travel |
| Surface transition | Days since playing on different surface | Adjustment period is real |
| H2H (surface-specific) | Win % against specific opponent on this surface | Only if 5+ matches exist |
| Playstyle matchup | Categorize styles, measure cross-style performance | Hard to quantify, high reward |

## Calculation Windows
- **Career**: Full career stats (stable but slow to reflect current form)
- **Rolling 52 weeks**: Last year of matches (good balance)
- **Rolling 26 weeks**: Last 6 months (captures recent form)
- **Last 10 matches**: Very recent (noisy but catches hot/cold streaks)

Use multiple windows as separate features — let the model learn which timeframe matters.

## Next Steps
1. Build feature calculation functions for Tier 1 metrics
2. Create a feature table in Supabase (player_id, date, feature_name, value, surface)
3. Backfill historical features for model training
4. Add Tier 2 features once Tier 1 pipeline is solid
5. Build a feature refresh pipeline that runs after new match data arrives

## Things to Watch Out For
- **Data leakage**: When calculating features for a match on date X, only use data from BEFORE date X. This is the #1 mistake in sports modeling. If you accidentally include the match result in its own features, your backtest will look incredible and your live model will fail.
- **Small sample sizes**: A player with 3 matches on grass does not have a reliable grass Elo. Set minimum match thresholds (e.g., 10+ matches on surface) before trusting surface-specific features.
- **Feature correlation**: Serve % and hold % are highly correlated. That's okay for tree models (XGBoost handles it), but it can cause issues in logistic regression. Consider which features are redundant.
- **Missing values**: Not every player has stats on every surface. Decide a strategy: impute with overall stats, drop the feature, or use the career average.
- **Aggregation period matters**: Career stats favor veterans. Recent form favors streaky players. Your model needs both perspectives.
- **Don't engineer in hindsight**: If you think of a feature because you know it would have predicted a specific upset, you're overfitting. Features should be motivated by tennis logic, not cherry-picked results.
