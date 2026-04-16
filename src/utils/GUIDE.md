# Utilities

## Purpose
Shared helper functions used across the entire project. Build these as you need them — don't over-engineer upfront.

## Expected Utilities

### Player Name Normalization
- Standardize player names across data sources (Sackmann, tennis-data.co.uk, odds APIs)
- Handle accents, abbreviations, name order differences
- Map all sources to a single canonical player_id
- This is one of the first things you'll need — data joining breaks without it

### Supabase Client
- Shared database connection wrapper
- Read from `.env` for credentials
- Common query patterns (get player, get matches, insert odds, etc.)

### Date and Time Helpers
- Convert between date formats across sources
- Timezone normalization (store everything in UTC)
- Rolling window calculators (last N days, last N matches)

### Odds Conversion
- Decimal ↔ American ↔ Fractional
- Implied probability with margin removal
- Multiple margin removal methods (basic normalization, Shin's method)

### Constants
- Surface types, tournament levels, minimum thresholds
- Store in `config/` and load here

## Things to Watch Out For
- **Build utilities on demand**: Don't create an elaborate utils library before you need it. Write a utility when you find yourself copying the same code a second time.
- **Keep functions pure**: Utilities should take inputs and return outputs. No side effects, no database writes, no state. This makes them easy to test.
- **Test your name matcher early**: Player name matching will save or cost you hours. Get it right on the first 50 players and the rest will follow.
