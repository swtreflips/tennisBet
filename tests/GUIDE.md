# Tests

## Purpose
Verify that data pipelines, feature calculations, and models produce correct results. You're making financial decisions based on this code — bugs cost real money.

## What to Test

### Priority 1 — Data Integrity
- Player name normalization returns consistent IDs
- Match data loader handles retirements and walkovers correctly
- No duplicate matches after loading from multiple sources
- Feature calculations never use future data (leakage test)

### Priority 2 — Feature Calculations
- Serve % calculation matches known examples
- Rolling windows correctly exclude current match
- Surface-specific features only use matches on that surface
- Missing data is handled as expected (not silently dropped or filled with wrong values)

### Priority 3 — Model Outputs
- Elo updates are symmetric (winner gain = loser loss)
- Win probabilities sum to 1.0 for any matchup
- Kelly fraction is between 0 and 1
- EV calculation matches hand-calculated examples

### Priority 4 — Decision Logic
- Bets are only recommended when edge > threshold
- Stake never exceeds max bet % of bankroll
- Daily exposure cap is enforced
- Stop-loss triggers at correct drawdown level

## Testing Approach
- Use `pytest` as the test framework
- Keep tests fast — mock Supabase calls in unit tests
- For data pipeline tests, use small fixture CSV files in `tests/fixtures/`
- Run tests before every model update or pipeline change

## Things to Watch Out For
- **Test the leakage check**: Write an explicit test that verifies features for match on date X do not include any data from date X or later. This is the single most important test in the project.
- **Use known examples**: For Elo and probability calculations, compute a few by hand and assert the code matches.
- **Don't test the framework**: You don't need to test that pandas groupby works. Test YOUR logic — the transformations, joins, and calculations specific to this project.
