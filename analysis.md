# Steam Game Market Analysis

## 1. Dataset Description
For this project I scraped public sale listings from Steam Store search results. I chose Steam because I am interested in gaming, and it felt more useful than doing a random example dataset. This run has 75 game listings. The fields are title, release date, original price, sale price, discount percent, review summary, positive review percent, review count, platforms, store URL, and page number.

## 2. Pipeline Description
The program first checks Steam's robots.txt. Then it uses requests to fetch three public sale search pages and checks the status code before parsing. BeautifulSoup finds each game listing and pulls out price, discount, review, and platform data. The cleaned rows are stored in a SQLite database with a Peewee Game model. The store key is unique, so the same games are not inserted again if I rerun the program. Then the database rows are loaded into Pandas for analysis and matplotlib is used to save a chart.

## 3. Findings
The average sale price was $17.62 and the average discount was 49.8%. The most common discount bucket was 26-50%. The groupby results compare count, average sale price, and average review percent by discount bucket. The chart, steam_discount_chart.png, shows how many games fall into each discount range. The biggest thing I noticed was that a larger discount does not always mean the best deal, because review quality still matters.

## 4. Ethical Considerations
I only used public listing-level pages and did not scrape accounts, usernames, emails, payment pages, or individual review text. The program checks robots.txt and uses time.sleep() between requests. I kept the request count small for a class project.

## 5. Limitations
This is only a small snapshot of Steam sales, so the results will change over time. It also depends on Steam's HTML staying similar. With more time, I would add genre, publisher, and developer data.
