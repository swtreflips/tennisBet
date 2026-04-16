# Logs

## Purpose
Track every prediction, bet signal, and outcome. This is your feedback loop — without it you're flying blind.

## Log Types

### 1. Bet Log (`bet_log.csv` + Supabase table)
Every bet signal the system generates, whether you act on it or not.

Fields: date, tournament, surface, round, player, opponent, model_prob, market_odds, implied_prob, edge, kelly_stake, recommended_stake, actual_stake, outcome, pnl, running_bankroll, running_roi, notes

### 2. Model Performance Log
Track model accuracy and calibration over time.

Fields: date, model_version, prediction_count, accuracy, log_loss, calibration_error, avg_edge_when_betting, roi

### 3. Pipeline Log
Track data pipeline runs for debugging.

Fields: timestamp, source, records_fetched, records_inserted, errors, duration

## Things to Watch Out For
- **Log even when you don't bet**: Tracking "no-bet" signals is just as important. You need to know if opportunities you skipped were actually profitable.
- **CSV as backup, Supabase as primary**: Always write a local CSV alongside the database. If Supabase has an issue, you don't lose your records.
- **Review weekly**: Set a habit of reviewing the bet log every week. Look for: is the model edge holding? Are certain surfaces or tournament types performing worse?
- **Never delete logs**: Even if you change models, keep old logs. They're your only record of what happened.
