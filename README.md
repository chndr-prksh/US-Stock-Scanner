# US Stock Scanner: Python technical-indicator screener for NYSE and NASDAQ stocks, published to Google Sheets

A free Python stock scanner (a single Jupyter notebook) that downloads a year of daily prices for about 450 US-listed stocks, calculates technical indicators such as RSI, MACD, ADX and Bollinger Bands with TA-Lib, and writes one row per stock to a Google Sheet. You then screen, sort and filter in the spreadsheet.

**Results spreadsheet:** [Stock scanner on Google Sheets](https://docs.google.com/spreadsheets/d/1gnMfp9wgAkY2t1i4peA6iwKY5zDOQmKKu6i_sr42xNY/edit#gid=2117517045)

> **Disclaimer:** This project is for educational and research purposes only and does not constitute financial advice. Trading involves risk.

## Contents

- [What it does](#what-it-does)
- [Indicators and output columns](#indicators-and-output-columns)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Setup](#setup)
- [Running the scanner](#running-the-scanner)
- [Using Google Sheets as the scanner UI](#using-google-sheets-as-the-scanner-ui)
- [Repository contents](#repository-contents)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## What it does

- **Scans a US stock universe** of about 450 large NYSE and NASDAQ names (Apple, Amazon, Microsoft, Alphabet and so on), listed in [`us_stocks.xlsx`](us_stocks.xlsx). Edit that file to scan your own list.
- **Pulls 52 weeks of daily adjusted OHLCV data** per stock from the [Tiingo](https://www.tiingo.com/) API.
- **Calculates momentum, trend and volatility indicators** (RSI, MACD, ADX, +DI/−DI, CCI, Williams %R, Bollinger Bands) with TA-Lib.
- **Adds screening fields** such as 5, 20, 50 and 200-day moving averages, 52-week highs and lows, recent highs and lows, average volume and a simple uptrend/downtrend label.
- **Publishes everything to Google Sheets** through the Sheets API (service account) and stamps the update time, so the sheet works as a shareable scanner dashboard.
- **Sends Telegram notifications** when a scan starts, when a stock fails, and when the scan finishes.
- **Saves a local copy** of the results as `us_stocks_data.xlsx`.

## Indicators and output columns

Each stock becomes one row with the latest trading day's values plus these fields:

| Group | Columns |
| --- | --- |
| Price | Open, High, Low, Close, Prev Close, previous 1–3 day opens and 2–3 day closes |
| Moving averages | 5, 20, 50 and 200-day average close, plus the previous day's 20, 50 and 200-day averages (for crossovers) |
| Highs and lows | 52-week high/low price, previous 52-week high/low, 20/120-day max close (the `5_D_Max_Close` column actually holds a 5-day average), 10/50-day max high and min low, previous 1–8 day highs and lows |
| Range | 100-day average daily range (high − low) |
| Volume | Volume, previous volume, 5/10/20-day average volume, 52-week high/low volume |
| Momentum | RSI (14), CCI (14), Williams %R (14), MACD (12, 26, 9) |
| Trend | ADX (14), Plus DI, Minus DI, Trend (`uptrend` / `downtrend` / blank) |
| Volatility | Upper, middle and lower Bollinger Bands (TA-Lib's default 5-day period, T3 moving average) |
| Pattern | `Candlestick_Pattern`, currently always blank (see [Known limitations](#known-limitations)) |

The **Trend** label is `uptrend` when the 14-day smoothed positive directional movement stayed above the negative one on every one of the last 20 days, `downtrend` for the reverse, and blank otherwise.

## How it works

1. Loads the NYSE holiday list ([`nyse_holidays.csv`](nyse_holidays.csv)) and the stock universe ([`us_stocks.xlsx`](us_stocks.xlsx)).
2. For each symbol, downloads daily adjusted prices from Tiingo, from 52 weeks before the previous weekday up to today.
3. Calculates the indicators and rolling statistics with Pandas, NumPy and TA-Lib, keeping only the latest row.
4. Merges the results with company names and writes the table to the `US_Stocks` tab of a Google Sheet, with the update timestamp in cell `BQ1`.
5. Posts progress and errors to a Telegram chat.

## Requirements

- Python 3.9 to 3.11 with Jupyter. `pandas` below 2.0 has no prebuilt packages for newer Python versions. (The notebook was last saved with Python 3.6.)
- [TA-Lib](https://ta-lib.org/) C library and its Python wrapper (`TA-Lib`)
- Python packages: `pandas` (below 2.0, because the notebook uses `DataFrame.append`), `numpy` (below 2.0, to match that `pandas`), `openpyxl`, `tiingo`, `gspread`, `oauth2client`, `google-api-python-client`, `requests`, `tqdm`
- A `candle_rankings.py` module that defines a `candle_rankings` dictionary. **The notebook imports it but it is not included in this repo**; [Setup](#setup) shows a one-line stand-in.
- A free [Tiingo](https://www.tiingo.com/) API key
- A Google Cloud service account with the Google Sheets API enabled
- A Telegram bot token and chat ID for notifications (optional if you edit the notebook, see [Setup](#setup))

There is no `requirements.txt` yet. A starting point:

```bash
pip install "pandas<2" "numpy<2" openpyxl tiingo gspread oauth2client google-api-python-client requests tqdm jupyter TA-Lib
```

Install the TA-Lib C library first, for example with `brew install ta-lib` on macOS.

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/chndr-prksh/US-Stock-Scanner.git
   cd US-Stock-Scanner
   ```

2. Install the requirements above, then create the missing `candle_rankings.py` next to the notebook. An empty dictionary is enough to run the notebook as it stands:

   ```bash
   echo "candle_rankings = {}" > candle_rankings.py
   ```

   If you fix candlestick detection, fill it with a rank for each pattern name, such as `{"CDLENGULFING_Bull": 1}`. The lowest rank wins when several patterns match.
3. Set up Google Sheets access:
   - Create a Google Cloud project and enable the Google Sheets API.
   - Create a service account and download its JSON key into the project folder.
   - Create a Google Sheet with a tab named `US_Stocks` and share it with the service account's email address.
4. Open `Stock_Scanner_Notebook_US-Main.ipynb` and replace the values hard-coded in it with your own:
   - `config['api_key']`: your Tiingo API key
   - the service-account JSON file name passed to `ServiceAccountCredentials.from_json_keyfile_name`
   - `spreadsheet_id`: the ID of your Google Sheet
   - the Telegram details: `token`, `chat_id` and the bot ID written into the `https://api.telegram.org/bot...` URLs. They appear in three cells: scan start, the scan loop and scan finished.

If you don't want Telegram notifications, remove the start and finish cells **and** replace the `requests.post` call in the scan loop's `except` block, for example with `print(stock, e)`. Otherwise the first stock that fails stops the scan, because `token` is no longer defined.

Keep your own keys out of Git, for example in environment variables or a git-ignored file.

## Running the scanner

```bash
jupyter notebook Stock_Scanner_Notebook_US-Main.ipynb
```

Run all cells. A progress bar shows each stock being scanned. When it finishes, the `US_Stocks` tab of your Google Sheet holds the latest indicators for every stock and `us_stocks_data.xlsx` is written locally.

## Using Google Sheets as the scanner UI

The sheet is the front end:

- Filter stocks by RSI, trend, distance from the 52-week high, volume spikes and more
- Sort by any indicator
- Build watchlists and apply conditional formatting
- Share scans with collaborators who don't use Python

## Repository contents

| File | What it is |
| --- | --- |
| `Stock_Scanner_Notebook_US-Main.ipynb` | The scanner: data download, indicators, Google Sheets upload, Telegram alerts |
| `us_stocks.xlsx` | Stock universe (`Symbol`, `Stock` name), about 450 rows |
| `nyse_holidays.csv` | NYSE market holidays used when working out the previous trading day |
| `Stock_Scanner_Notebook_US.zip` | An archived earlier copy of the notebook and data files |

## Known limitations

- The stock universe and holiday list date from 2020 (for example, Meta is still listed as `FB`), so some symbols may fail or need updating.
- In `get_stock_data`, the `high` input passed to TA-Lib is the closing price, so Plus DI, Minus DI, ADX, CCI and Williams %R are calculated from close/low/close rather than high/low/close. The `Trend` label and the high/low columns use the real highs.
- `prev_weekday` only steps back over weekends; because of how its condition is written, holidays in `nyse_holidays.csv` are not actually skipped.
- The `Candlestick_Pattern` column is always blank. The notebook passes only the latest bar to TA-Lib's pattern functions, and they all need earlier bars for comparison. Passing recent history to `recognize_candlestick` and keeping the last row would fix it.
- The previous-day 20, 50 and 200-day averages use one day fewer than their names say (19, 49 and 199 closes), which slightly affects crossover checks.
- The RSI zone label (`Overbought` / `Bullish` / `Bearish` / `Oversold`) is calculated but not included in the published columns.
- A stock that fails (for example, an unknown symbol) is skipped and reported to Telegram; the scan carries on.
- The notebook depends on older library versions (`pandas` below 2.0, `oauth2client`).
- `candle_rankings.py` is not in the repo.
- There is no scheduler; you run the notebook yourself.

## Roadmap

- Scheduled scans (cron / Airflow)
- Buy / sell / hold signal generation
- Alerts via email, Slack or Telegram
- Strategy-based scanners
- Optional web dashboard

## Contributing

Contributions and feature requests are welcome. Please open an issue or submit a pull request.

## License

MIT License. (A `LICENSE` file has not been added to the repository yet.)

---

If this project helps you, consider giving it a star on GitHub.
