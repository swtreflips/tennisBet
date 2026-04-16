# TenisBet — Tennis Betting Decision System

## Mission
Build a data-driven decision system that identifies positive expected value (+EV) betting opportunities in professional tennis by combining statistical modeling with market analysis.

## Scope
- **Players**: ATP Top 100 (by current ranking)
- **Tournaments**: Grand Slams, Masters 1000, ATP 500, ATP 250
- **Surfaces**: Hard, Clay, Grass (modeled separately)
- **Markets**: Pre-match winner (expand to sets/games later)

## Tech Stack
- **Language**: Python 3.11+
- **Database**: Supabase (PostgreSQL)
- **Core Libraries**: pandas, numpy, scikit-learn, xgboost, requests, supabase-py
- **Notebooks**: Jupyter (exploration and analysis)
- **Scheduling**: cron or Task Scheduler for automated data pulls

## Project Structure
```
tenisBet/
├── CLAUDE.md
├── requirements.txt
├── .env                    # Supabase keys, API keys (never commit)
├── data/
│   ├── raw/                # Raw data pulls (CSV, JSON)
│   ├── processed/          # Cleaned, feature-engineered datasets
│   └── backtest/           # Historical backtest results
├── src/
│   ├── ingestion/          # Data pipeline: fetch, parse, store
│   ├── features/           # Feature engineering and transformations
│   ├── models/             # Elo, logistic regression, XGBoost
│   ├── market/             # Odds collection, implied probability
│   ├── decision/           # EV calc, Kelly sizing, bet signals
│   └── utils/              # Shared helpers and constants
├── notebooks/              # Jupyter notebooks for exploration
├── tests/                  # Unit and integration tests
├── config/                 # Configuration files (surfaces, thresholds)
└── logs/                   # Bet tracking, model performance logs
```

## Data Sources
| Source | What it provides | Cost | Update frequency |
|--------|-----------------|------|-----------------|
| Jeff Sackmann's `tennis_atp` (GitHub) | Historical match results, stats, rankings since 1968 | Free | Weekly |
| tennis-data.co.uk | Historical match results + closing odds from multiple bookmakers | Free | After each tournament |
| ATP official site | Current stats, rankings, tournament draws | Free | Daily |
| The Odds API (or similar) | Live and pre-match odds from multiple bookmakers | Free tier available | Real-time |

### Data Refresh Cadence
- **During active tournament weeks**: Daily pulls for results, stats, and odds
- **Off weeks**: Weekly pulls for rankings and historical data updates
- **Odds**: Pull as close to match time as practical for most accurate market prices

---

## PHASE 1 — Probability Foundations

### Goal
Understand how tennis outcomes behave probabilistically before touching any model.

### Key Concepts

**Tennis scoring is hierarchical**: Point → Game → Set → Match. This structure *amplifies* small skill differences. A player who wins 55% of points can win 80%+ of matches. This amplification is the foundation of everything.

**Point-level probability is the atom of tennis**:
- Each player has a serve win % and return win %
- From these two numbers, you can estimate the probability of winning a game, a set, and a match
- This is where all models ultimately start

**Binomial thinking**:
- If a player wins 65% of service points, what's the probability they hold serve?
- Over many points, small edges compound into large outcome differences
- This is not theory — it's the math that makes tennis modeling work

**Variance is real and unavoidable**:
- A 60% favorite still loses ~40% of the time
- Break point conversion is high variance (small sample within a match)
- Tiebreaks are nearly coin flips even between unequal players
- The worse player wins more often than most people think

### Deliverable
Jupyter notebooks in `notebooks/` demonstrating:
- Point → game → set → match probability calculations
- How small serve % edges translate to match win probability
- Variance simulations showing upset frequency

---

## PHASE 2 — Tennis Statistics Landscape

### Goal
Understand what actually drives match outcomes and build the data foundation.

### Core Metrics (Features)
| Category | Metrics | Why it matters |
|----------|---------|---------------|
| **Serve strength** | 1st serve %, 1st serve points won %, 2nd serve points won %, ace rate, hold % | The most predictive single category in tennis |
| **Return strength** | Return points won %, break rate, return games won % | Separates good players from great ones |
| **Surface performance** | All metrics split by Hard/Clay/Grass | Players perform VERY differently across surfaces |
| **Recent form** | Last 10 matches win %, last 30 days performance | Captures current level vs career averages |
| **Fatigue indicators** | Matches played in last 7/14/30 days, 5-set matches recently | Especially relevant in Grand Slams and back-to-back events |
| **Head-to-head** | H2H record (surface-specific) | Use with caution — small samples make this noisy |

### Critical Questions for Every Stat
- Is this metric **stable** (predictive) or **noisy** (random)?
- Does it predict **future** matches or just describe **past** ones?
- Is it already **priced into the odds**?

### Deliverable
- Supabase tables populated with historical match data and player stats
- Data pipeline scripts in `src/ingestion/`
- Feature tables in `src/features/`

---

## PHASE 3 — Modeling

### Goal
Convert tennis data into win probabilities.

### Model Progression (build in this order)

#### Tier 1: Surface-Specific Elo (START HERE)
Elo is foundational. It works because it:
- Updates player strength dynamically after each match
- Requires only match results (win/loss)
- Is simple to implement and interpret

**Enhancements**:
- Separate Elo ratings per surface (Hard, Clay, Grass)
- Recency weighting (recent matches count more)
- K-factor tuning (how fast ratings adjust)

**Key question**: "How strong is this player *right now* on *this surface*?"

#### Tier 2: Logistic Regression
Use Elo difference + additional features as inputs:
- Surface-specific Elo gap
- Recent form differential
- Serve/return stat differentials

**Output**: Calibrated win probability

#### Tier 3: XGBoost
For capturing non-linear patterns and interactions:
- Same features as Tier 2
- Can find patterns logistic regression misses
- Requires more careful validation to avoid overfitting

#### Skip for now
- **Deep Learning**: ATP Top 100 doesn't generate enough data to justify neural networks
- **Reinforcement Learning**: Interesting concept for bet sizing, but overkill at this stage

### Modeling Principles
- Every model must beat the previous tier to justify its complexity
- Always ask: "Is this improving predictions, or just adding complexity?"
- Calibration matters more than accuracy (if you say 70%, it should win ~70% of the time)

### Deliverable
- Model code in `src/models/`
- Model that outputs P(win) for any ATP Top 100 matchup
- Calibration plots and accuracy metrics in `notebooks/`

---

## PHASE 4 — Market Analysis

### Goal
Compare your model's probabilities against what the betting market implies.

### Betting Fundamentals

**How odds work**:
- Decimal odds of 1.80 mean: bet $1, get $1.80 back if you win
- Implied probability = 1 / odds → 1/1.80 = 55.6%

**Bookmaker margin (overround)**:
- Both sides of a match add up to MORE than 100% (that's the bookmaker's edge)
- Example: Player A at 1.80 (55.6%) + Player B at 2.10 (47.6%) = 103.2%
- You must **remove the margin** to get true implied probabilities
- Simplest method: normalize both sides to sum to 100%

**What "value" means**:
- Value = your probability is HIGHER than the market's implied probability
- Example: Your model says 62%, market implies 55% → you have a 7% edge
- You ONLY bet when you believe you have an edge

### Edge Detection Pipeline
1. Pull current odds from multiple bookmakers
2. Convert to implied probabilities (margin removed)
3. Compare against your model's P(win)
4. Flag matchups where model edge exceeds your threshold

### Key Question
"Is this real edge, or is my model wrong?" — Always ask this. The market is usually right.

### Deliverable
- Odds pipeline in `src/market/`
- Dashboard or log showing model vs market for upcoming matches

---

## PHASE 5 — Decision System

### Goal
Turn identified edges into a disciplined betting process.

### Components

#### 1. Expected Value (EV)
```
EV = (P_win × profit_if_win) - (P_lose × stake)
```
- Only bet when EV > 0
- Higher EV = better opportunity (but not always — consider variance)

#### 2. Bet Sizing: Kelly Criterion
```
Kelly % = (bp - q) / b
where: b = decimal odds - 1, p = your probability, q = 1 - p
```
- **Use Half-Kelly**: Full Kelly is too aggressive. Half-Kelly gives ~75% of the growth with much less variance
- This automatically sizes bets proportional to your edge

#### 3. Bankroll Management Rules
| Rule | Value | Why |
|------|-------|-----|
| Max single bet | 3% of bankroll | Protects against model errors on single bets |
| Max daily exposure | 10% of bankroll | Limits correlated losses |
| Stop-loss | Pause if bankroll drops 20% from peak | Forces review of model/approach |
| Minimum edge threshold | 3%+ edge required | Filters noise — small edges may not be real |
| Minimum odds | 1.30+ | Very low odds = high risk for tiny profit |

#### 4. Bet Logging (NON-NEGOTIABLE)
Every bet signal and every placed bet must be logged:
- Date, match, players, tournament, surface
- Model probability, market odds, implied probability
- Edge size, Kelly stake, actual stake
- Outcome, profit/loss
- Running bankroll, running ROI

This is how you know if the system works. Without logging, you're guessing.

### Deliverable
- Decision engine in `src/decision/`
- Bet log system (Supabase table + local CSV backup)
- System that outputs: BET / NO BET + recommended stake for each match

---

## PHASE 6 — Advanced Edge

### Goal
Find edges that most bettors and basic models miss.

### Feature Engineering (Biggest Opportunity)
| Feature | Why it matters |
|---------|---------------|
| Surface-specific serve advantage | A big server's edge on grass ≠ their edge on clay |
| Fatigue / scheduling | Back-to-back tournaments, continent changes, 5-set matches |
| Travel | Flying from Europe to Asia mid-season affects performance |
| Playstyle matchups | Big server vs weak returner, grinder vs aggressive baseliner |
| Weather / conditions | Altitude, humidity, indoor vs outdoor affect ball speed |

### Tournament Context
- **Early rounds vs finals**: Motivation and focus vary
- **Ranking points at stake**: Players protecting ranking may try harder
- **Injury signals**: Withdrawal patterns, medical timeouts in recent matches
- **Scheduling quirks**: Day vs night sessions, rest days between matches

### Market Timing
- Odds move as money comes in — early odds vs closing odds can differ significantly
- Track where odds move and whether your edge persists at closing
- Generally: bet early if you think the line will move against you

### Deliverable
- Enhanced feature set feeding back into Phase 3 models
- Analysis of which advanced features actually improve predictions

---

## Backtesting Framework

### Why This Exists
No model goes live without historical validation. Period.

### Method: Walk-Forward Validation
1. Train on data up to date X
2. Predict matches from date X to X + window
3. Slide forward, retrain, repeat
4. Never let the model see future data

### Metrics to Track
| Metric | What it tells you |
|--------|------------------|
| Accuracy | % of correct predictions (not enough alone) |
| Calibration | When you say 70%, does it win ~70%? |
| Log loss | How confident and correct are your probabilities? |
| Simulated ROI | If you had bet using this model, what would your return be? |
| Max drawdown | Worst peak-to-trough bankroll decline |
| Sharpe ratio | Return adjusted for volatility |

### Rules
- Minimum 1 full year of walk-forward backtesting before considering real money
- Backtest on multiple surfaces and tournament types
- If backtested ROI is negative or barely positive → the model isn't ready
- Store all backtest results in `data/backtest/`

---

## Key Principles

1. **Simplicity first**: Elo → logistic regression → XGBoost. Only add complexity when it demonstrably improves predictions.
2. **Every feature earns its place**: If a feature doesn't improve out-of-sample predictions, remove it.
3. **Respect the market**: The betting market is usually right. Your edge, if it exists, will be small. That's okay.
4. **Never skip backtesting**: A model that looks good on paper but wasn't validated historically is worthless.
5. **Log everything**: You can't improve what you don't measure.
6. **Discipline over intuition**: The system makes decisions, not your gut. If you override the system, log why.
7. **Small edges + volume + discipline = profit**: You won't win every bet. You're playing for long-term expected value.

---

## Development Order
1. Set up Supabase tables and data pipeline (Phase 2)
2. Build probability notebooks (Phase 1 — can run in parallel)
3. Implement Elo model (Phase 3, Tier 1)
4. Add odds pipeline (Phase 4)
5. Build decision engine (Phase 5)
6. Backtest everything
7. Iterate with advanced features (Phase 6)
8. Graduate to Tier 2/3 models only if Tier 1 leaves clear room for improvement
