# Intro
This is an UNOFFICIAL Python wrapper for the Official MLB StatsAPI (https://statsapi.mlb.com)

### Installing from PyPI
In the command line, copy and paste the following:
```python
pip install simplestats-mlb
```

### Quickstart
I wrote this library with the intention of making baseball data retrieval as intuitive and robust as possible. The class and function names should speak for themselves but if you need a good starting point, read on.
```python
import mlb

# Creating an instance of the Person class
p = mlb.Person(547989)

```



Data
----
Many of the functions utilize data gathered from statsapi.mlb.com. Additionally, the Chadwick Database and Baseball-Reference.com website is used as a supplement to the API data. There are useful CSV files representing this data that can be accessed at anytime by calling one of the functions below.

* `people()`
  * Get a dataframe of people and their different data IDs
* `bios()`
  * Get a dataframe of quick facts of people
* `teams()`
  * Get a dataframe of teams/franchises' information for each season
* `leagues()`
  * Get a dataframe of leagues' information for each season
* `venues()`
  * Get a dataframe of information for every ballpark
* `seasons()`
  * Get a dataframe of information detailing different start & end dates for each season

Alternatively, this data can be retrieved by the user by using the API functions

** NOT CONFIGURED YET **