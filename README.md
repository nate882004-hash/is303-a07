# Steam Game Market Scraper

This is my IS 303 capstone project. I wanted to do something more interesting than a random practice dataset, so I built a pipeline around Steam sale listings. Since I like games and marketplace-type data, this felt like a better fit for me.

The project scrapes public Steam sale search pages, stores the game data in a SQLite database with Peewee, analyzes the data with Pandas, and makes a chart with matplotlib.

## Project Question

Which Steam sale listings seem like the best deals based on price, discount percentage, and review sentiment?

## Why I Chose This

I chose Steam because it connects more to stuff I actually care about. A lot of games are constantly on sale, but a big discount does not always mean it is actually a good deal. I wanted to compare sale price, discount percentage, and review data to see what patterns showed up.

## Files in This Repo

* `steam_game_pipeline.py` - the main Python file
* `steam_games.db` - the SQLite database
* `steam_discount_chart.png` - the chart created by matplotlib
* `analysis.md` - the required write-up
* `requirements.txt` - the packages needed to run the project

## How to Run It

First install the packages:

```bash
pip install -r requirements.txt
```

Then run the program:

```bash
python steam_game_pipeline.py
```

The program checks Steam's robots.txt file, scrapes three public sale search pages, stores the results in the database, analyzes the data, prints the findings, creates a chart, and writes the analysis file.

## What the Program Collects

For each game listing, the program tries to collect:

* title
* release date
* original price
* sale price
* discount percent
* review summary
* positive review percent
* review count
* supported platforms
* store URL
* page number

## Ethical Notes

I kept the scrape small and only used public Steam search result pages. I did not scrape account information, usernames, emails, payment pages, or individual review text. The code checks robots.txt and waits between page requests so it is not hitting the site too fast.

## Limitations

This is just a small snapshot of Steam sale listings, so the results could change depending on when the program is run. It also depends on Steam's HTML structure staying mostly the same. If I had more time, I would add genre, developer, and publisher data so the analysis could go deeper.
