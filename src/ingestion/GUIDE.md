# Data Ingestion Pipeline

## Purpose
Fetch, parse, and store tennis match data, player stats, and rankings into Supabase.

## Data Sources to Integrate

### 1. Jeff Sackmann's tennis_atp (GitHub)
- **URL**: github.com/JeffSackmann/tennis_atp
- **What**: Match results, player stats, rankings since 1968
- **Format**: CSV files updated weekly
- **Priority**: HIGH — this is your primary historical dataset
- **Approach**: Clone the repo, parse CSVs, load into Supabase
- **Watch out for**:
  - Column names change slightly across years
  - Some older matches have missing stats (serve %, break points, etc.)
  - Player names have inconsistencies (accents, abbreviations) — normalize early
  - Retirements and walkovers need special handling (don't treat as normal wins)

### 2. tennis-data.co.uk
- **URL**: tennis-data.co.uk
- **What**: Match results + closing odds from multiple bookmakers
- **Format**: Excel/CSV files per tournament
- **Priority**: HIGH — only free source of historical odds
- **Watch out for**:
  - Odds columns vary by year (bookmakers get added/removed)
  - Some tournaments are missing
  - Match the player names to Sackmann's data (they use different formats)

### 3. ATP Official Stats
- **What**: Current rankings, tournament draws, live stats
- **Priority**: MEDIUM — supplementary, use for current season
- **Watch out for**:
  - No official public API — you may need to scrape
  - Rate limit your requests, be respectful
  - Data format can change without notice

### 4. Odds API (or similar)
- **What**: Live and pre-match odds from multiple bookmakers
- **Priority**: MEDIUM — needed for Phase 4 but not for initial model building
- **Watch out for**:
  - Free tiers have request limits
  - Odds change constantly — store timestamps with every pull
  - Different bookmakers have different market availability

## Supabase Tables to Create

### `players`
- player_id, name, country, birth_date, hand (L/R), height
- Deduplicated, normalized names

### `rankings`
- player_id, ranking_date, rank, ranking_points
- Weekly snapshots

### `matches`
- match_id, tournament_id, date, surface, round
- winner_id, loser_id, score
- winner stats (serve %, break points, etc.)
- loser stats

### `tournaments`
- tournament_id, name, surface, level (Grand Slam, Masters, 500, 250)
- location, start_date

### `odds`
- match_id, bookmaker, player_id, odds, timestamp
- Store odds for BOTH players

## Next Steps (Build Order)
1. Set up Supabase project and create tables with proper schemas
2. Write a loader for Sackmann CSV files → `players` + `matches` tables
3. Write a loader for tennis-data.co.uk → `odds` table (join on match)
4. Build a rankings updater
5. Add scheduling (daily/weekly pulls)
6. Write data validation checks

## Things to Watch Out For
- **Player ID matching across sources**: This is the hardest part. Build a player name normalization utility in `src/utils/` early.
- **Duplicate matches**: Same match can appear in multiple sources. Deduplicate by date + players + tournament.
- **Timezone handling**: Store all dates in UTC.
- **Retirements/walkovers**: Flag these. Don't feed them to models as normal match outcomes.
- **Missing data**: Many older matches lack detailed stats. Your models need to handle gaps gracefully.
- **Rate limiting**: If scraping anything, add delays. Getting IP-banned loses you a data source.
- **.env security**: Supabase keys go in `.env`, never committed to git. Add `.env` to `.gitignore` immediately.
