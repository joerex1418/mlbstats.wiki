## Classes
### `Player`
### `Team`
### `Franchise`
### `League`
### `Game`
The `mlb.Game` object, once initiated, holds all information about a game at the moment it is called (see "timecode" for getting a snapshot of the game at a specific point in time). The following methods can be called to retrieve this information

#### `overview()`

#### `situation()`

#### `matchup_info()`

#### `event_log()`

#### `matchup_info()`

#### `matchup_eventt_log()`

#### `away_batting_stats()`

- Returns a Pandas Dataframe of game batting stats for the away team

#### `away_pitching_stats()`

#### `away_fielding_stats()`

#### `home_batting_stats()`

#### `home_pitching_stats()`

#### `home_fielding_stats()`

---

## Functions


---

## Data
Many of the functions utilize data gathered from `statsapi.mlb.com` as well as numerous other sources/repositories. There are useful CSV files representing this data that can be viewed at anytime by calling the respective function

`mlb.bios()`