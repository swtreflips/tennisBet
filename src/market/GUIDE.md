# Market Analysis

## Purpose
Collect betting odds, convert them to implied probabilities, and compare against your model to identify edges.

## Core Concepts

### Odds Formats
| Format | Example | To implied probability |
|--------|---------|----------------------|
| Decimal | 1.80 | 1 / 1.80 = 55.6% |
| American (+) | +150 | 100 / (150 + 100) = 40% |
| American (-) | -200 | 200 / (200 + 100) = 66.7% |

Use decimal odds internally — they're the simplest to work with.

### Bookmaker Margin (Overround)
Bookmakers don't offer fair odds. Both sides add up to more than 100%.

**Example**:
- Player A: 1.80 → 55.6%
- Player B: 2.10 → 47.6%
- Total: 103.2% (the extra 3.2% is the bookmaker's margin)

**Removing the margin** (basic method — normalize):
- Fair P(A) = 55.6% / 103.2% = 53.9%
- Fair P(B) = 47.6% / 103.2% = 46.1%
- Total: 100%

There are more sophisticated margin removal methods (Shin's model, odds ratio method) but normalization works fine to start.

### What "Sharp" vs "Soft" Odds Mean
- **Sharp bookmakers** (Pinnacle, Betfair exchange): Odds set by sophisticated bettors. These are the closest to "true" probabilities.
- **Soft bookmakers** (Bet365, William Hill, etc.): Odds aimed at recreational bettors. Sometimes offer better value but will limit winning accounts.
- **Closing line**: The odds at match start. This is the most efficient price. If your model consistently beats the closing line, you likely have real edge.

## Implementation Plan

### 1. Historical Odds Pipeline
- Source: tennis-data.co.uk provides closing odds from multiple bookmakers
- Parse and store alongside match data
- Use Pinnacle odds as the "market benchmark" when available

### 2. Live Odds Pipeline
- Source: The Odds API (or similar)
- Pull odds for upcoming matches
- Store with timestamps (odds move — you want to see the trajectory)
- Pull from multiple bookmakers to find the best available price

### 3. Edge Calculator
```
edge = model_probability - market_implied_probability
```
- Positive edge = potential value bet
- Set a minimum threshold (start with 3%) to filter noise

### 4. Market Efficiency Tracker
- Track how often your model beats the closing line
- If you consistently beat closing Pinnacle odds, your model has genuine predictive power
- This is the single best indicator of a profitable model

## Next Steps
1. Build odds parser for tennis-data.co.uk historical files
2. Join odds data to match results in Supabase
3. Build implied probability converter (with margin removal)
4. Sign up for The Odds API (or alternative) for live odds
5. Build edge detection pipeline: model P(win) vs market P(win)
6. Create alerts/dashboard for upcoming matches with edge > threshold

## Things to Watch Out For
- **The market is very efficient**: Especially at the ATP level, closing odds are hard to beat. Expect small edges (2-7%), not big ones. If your model regularly shows 15%+ edges, your model is probably wrong, not the market.
- **Line movement matters**: Odds at posting vs odds at close can differ significantly. Early value can disappear. Track when you would have bet vs when the match starts.
- **Best odds vs single bookmaker**: Always compare odds across bookmakers. A bet that's +EV at one bookmaker might be -EV at another. The Odds API gives you multiple bookmakers at once.
- **Account limitations**: Soft bookmakers will limit or close accounts that win consistently. Don't assume you can always get the odds you see posted.
- **Odds data quality**: Historical odds from tennis-data.co.uk are closing odds only. You don't know what the opening line was or how it moved.
- **Don't bet into bad odds**: Even if your model shows edge, if the available odds are worse than what your edge calculation assumed, the edge is gone. Always verify the current odds before deciding to bet.
- **Liquidity**: Exchange markets (Betfair) give better odds but may have low liquidity for smaller ATP events. You might not get your full stake matched.
