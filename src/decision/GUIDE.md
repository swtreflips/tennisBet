# Decision System

## Purpose
Turn identified edges into disciplined, sized bets with strict bankroll management. This is where probability becomes profit (or loss).

## Core Components

### 1. Expected Value (EV) Calculation
```
EV = (P_win x net_profit) - (P_lose x stake)

Simplified per $1 staked:
EV = (your_prob x (decimal_odds - 1)) - (1 - your_prob)
```

**Example**:
- Your model: P(win) = 62%
- Decimal odds: 1.80 (implied 55.6%)
- EV = (0.62 x 0.80) - (0.38 x 1.00) = 0.496 - 0.38 = +$0.116 per dollar
- This is a +11.6% EV bet — solid.

**Rule**: Only bet when EV > 0. Ideally, only bet when EV > 3% (noise filter).

### 2. Kelly Criterion (Bet Sizing)
```
Kelly fraction = (b * p - q) / b
where: b = decimal_odds - 1, p = your_prob, q = 1 - p
```

**Example**:
- p = 0.62, odds = 1.80, b = 0.80, q = 0.38
- Kelly = (0.80 x 0.62 - 0.38) / 0.80 = 0.121 / 0.80 = 15.1%

**USE HALF-KELLY**: Full Kelly is mathematically optimal but assumes your probabilities are perfect (they're not). Half-Kelly gives ~75% of the growth with dramatically less variance and drawdown.
- Half-Kelly in this example: 7.6% of bankroll

### 3. Bankroll Management Rules

| Rule | Setting | Rationale |
|------|---------|-----------|
| Starting bankroll | Define a fixed amount you can afford to lose 100% of | This is not investment money. This is risk capital. |
| Half-Kelly sizing | 50% of Kelly fraction | Accounts for model uncertainty |
| Max single bet | 3% of current bankroll | Even Half-Kelly can suggest too much on high-edge bets |
| Max daily exposure | 10% of bankroll | Limits correlated losses (same-day matches) |
| Stop-loss trigger | Pause if bankroll drops 20% from peak | Forces model review before continuing |
| Recovery rule | After stop-loss, paper trade for 2 weeks before resuming | Confirms the model still works |
| Minimum edge | 3%+ model edge over market | Below this, the edge is likely noise |
| Minimum odds | 1.30+ | Very short odds = tiny profit, massive downside |

### 4. Bet Signal Pipeline
For each upcoming match:
1. Calculate model P(win) for both players
2. Pull current best available odds
3. Calculate implied probability (margin removed)
4. Calculate edge: model_P - market_P
5. If edge > threshold → calculate Kelly stake → apply Half-Kelly → cap at max bet
6. Output: BET / NO BET + recommended stake + reasoning

### 5. Bet Logging (Non-Negotiable)
Every signal and every placed bet gets logged. Schema:

| Field | Example |
|-------|---------|
| date | 2026-04-15 |
| tournament | Monte Carlo Masters |
| surface | Clay |
| round | R32 |
| player_bet_on | Sinner |
| opponent | Rublev |
| model_prob | 0.68 |
| market_odds | 1.65 |
| implied_prob | 0.606 |
| edge | 0.074 |
| kelly_fraction | 0.089 |
| recommended_stake | 4.5% |
| actual_stake | 4.5% |
| outcome | W |
| profit_loss | +$29.25 |
| running_bankroll | $1029.25 |
| running_roi | +2.9% |

## Paper Trading Phase
Before risking real money:
1. Run the full pipeline on live matches
2. Log every signal as if you were betting (but don't place real bets)
3. Track for at least 4-8 weeks (100+ signals minimum)
4. Analyze: Is the model profitable on paper? Is calibration holding?
5. Only go live if paper trading shows consistent +EV over a meaningful sample

## Next Steps
1. Build EV calculator function
2. Build Kelly sizing function (with Half-Kelly default)
3. Create bankroll management module with all rules above
4. Build bet signal pipeline that combines model + market data
5. Create logging system (Supabase table + CSV backup)
6. Implement paper trading mode (full pipeline, no real money)
7. Build a simple dashboard or daily report for signals

## Things to Watch Out For
- **Your model's probabilities are estimates, not truth**: The Kelly formula assumes perfect probability knowledge. You don't have that. Half-Kelly compensates, but always remember you're working with approximations.
- **Variance will test your discipline**: You will have losing weeks. You will have losing months. If your backtest shows +5% ROI, you'll still have extended drawdowns. This is normal. The stop-loss rule exists to protect you from real model failure vs normal variance.
- **Don't chase losses**: After a loss, the system should operate exactly the same. If you increase bets to "win it back," you've abandoned the system.
- **Correlated bets**: 3 bets on the same day at the same tournament are not independent. A surface-specific factor (rain, heat) could affect all of them. The daily exposure cap helps here.
- **Emotional override tracking**: If you ever override the system (bet when it says don't, or skip when it says bet), LOG IT with your reason. Review these weekly. If you're overriding often, you don't trust your model — fix the model, don't abandon the system.
- **Bankroll is always current bankroll**: Kelly sizing uses your CURRENT bankroll, not your starting bankroll. As you win, bets grow. As you lose, bets shrink. This is a feature — it makes ruin nearly impossible if you follow the rules.
