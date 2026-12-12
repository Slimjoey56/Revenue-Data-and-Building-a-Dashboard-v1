# Tesla and GameStop: Stock Price vs Revenue Dashboard

**Combining stock price history from the yfinance API with revenue figures scraped from the web, to show whether share prices moved with company fundamentals.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![yfinance](https://img.shields.io/badge/yfinance-API-6001D2) ![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4B8BBE) ![IBM Data Science](https://img.shields.io/badge/IBM-Data%20Science%20Certificate-052FAD?logo=ibm&logoColor=white)

![Tesla share price vs revenue](images/tesla_dashboard.png)

## What I did

1. **Price data from an API:** downloaded the full daily price history for Tesla (TSLA) and GameStop (GME) with `yfinance`.
2. **Revenue data by web scraping:** parsed historical revenue tables from HTML with BeautifulSoup, removed `$` and `,` characters, dropped empty rows and converted the values to numbers.
3. **Dashboard:** wrote a `make_graph` function that plots share price and revenue on aligned time axes for each company.

## Observations

- **Tesla:** revenue grew steadily from 2016 onwards, while the share price stayed flat until 2020 and then rose very sharply, much faster than revenue.
- **GameStop:** revenue peaked around 2011–2016 and then declined, yet the share price spiked in early 2021 during the retail-driven short squeeze. The spike had nothing to do with the company's revenue.

![GameStop share price vs revenue](images/gamestop_dashboard.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook "Revenue Data and Building a Dashboard-v1.ipynb"
```

Part of the IBM *Python Project for Data Science* course. Related: [scraping_Stocks_website](https://github.com/Slimjoey56/scraping_Stocks_website).

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
