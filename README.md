<a href="https://steadydata.co"><img src="header.svg" width="100%" alt="Siddharth Kumar, Founder of SteadyData. SteadyData monitors competitor prices, stock and catalog changes for online stores: a price change on a competitor store page is checked and arrives as a clean, verified what-changed report row."></a>

# Siddharth, Founder @ SteadyData

Siddharth Kumar is the founder of SteadyData, an e-commerce data service that monitors competitor prices, stock and catalog changes for online stores and sends verified change reports daily or weekly.

**[steadydata.co](https://steadydata.co)** · [siddharthkumar.com](https://siddharthkumar.com) · [LinkedIn](https://www.linkedin.com/in/siddharthkumarx/) · [siddharth@steadydata.co](mailto:siddharth@steadydata.co)

Price monitoring · competitor price tracking · stock monitoring · e-commerce data · web scraping · data extraction

## What SteadyData does

- Tracks competitor prices, sales, stock and catalog changes on the online stores you name.
- Sends a verified change report daily or weekly: Excel/CSV + PDF, or Google Sheets. Fixes are included when a site changes.
- Public data only.

## See it working

| Where | What you see |
|:---|:---|
| **[Live price monitor](https://steadydata.co/live-data/)** | Prices, sales and stock from 100+ US online stores, checked daily and open to everyone. |
| **[US online store prices, November 2026](https://steadydata.co/insights/us-online-store-prices-november-2026/)** | What prices at US online stores did in November 2026. |
| **[Agency partners](https://steadydata.co/partners/)** | For agencies that want competitor price data for their store clients. |
| **[Guides](https://steadydata.co/guides/)** | SteadyData's guides for online store owners and agencies. |

## Live proof

| Project | What it does | Proof |
|:---|:---|:---|
| **[ecommerce-price-monitor](https://github.com/siddharthkumarx/ecommerce-price-monitor)** | 100+ US online stores checked daily: prices, sales and stock | [![Rows in the latest run](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/siddharthkumarx/ecommerce-price-monitor/main/data/badges/rows-today.json)](https://github.com/siddharthkumarx/ecommerce-price-monitor/blob/main/data/latest/snapshot.csv) [![Runs delivered](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/siddharthkumarx/ecommerce-price-monitor/main/data/status.json&query=%24.schedule.delivered&label=runs%20delivered&color=0E8A7D)](https://github.com/siddharthkumarx/ecommerce-price-monitor/blob/main/data/status.json) [![On time since 22 Nov](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/siddharthkumarx/ecommerce-price-monitor/main/data/badges/on-time-runs.json)](https://github.com/siddharthkumarx/ecommerce-price-monitor/blob/main/data/status.json) · [Live monitor](https://steadydata.co/live-data/) · [Dashboard](https://siddharthkumar.com/ecommerce-price-monitor/) · [Repo](https://github.com/siddharthkumarx/ecommerce-price-monitor) |
| **[job-postings-pipeline](https://github.com/siddharthkumarx/job-postings-pipeline)** | Daily open jobs at 1,500 US tech companies | As of 3 Dec 2026: 64,328 open jobs · 1,486 of 1,500 job boards read · second-source spot check of 30 random jobs: 30 of 30 matched · [Dashboard](https://siddharthkumar.com/job-postings-pipeline/) · [Repo](https://github.com/siddharthkumarx/job-postings-pipeline) |

As of 3 Dec 2026, ecommerce-price-monitor had 117 US online stores in its daily run and 64,080 prices live, had delivered 35 daily runs with 0 missed (1 more was held back rather than publish doubtful data), started 17 of 18 runs on time since 22 Nov, and matched 62 of 62 sample prices against a second source.

## Projects

| Project | In plain words |
|:---|:---|
| [ecommerce-price-monitor](https://github.com/siddharthkumarx/ecommerce-price-monitor) | 100+ US online stores checked daily: prices, sales and stock, as a spreadsheet and a live dashboard. |
| [job-postings-pipeline](https://github.com/siddharthkumarx/job-postings-pipeline) | Every open job at 1,500 US tech companies, collected daily into one clean table. |
| [cross-store-price-comparison](https://github.com/siddharthkumarx/cross-store-price-comparison) | The same products compared across US online stores, matched by barcode, with the lowest price and the price gap. |
| [scrapeplanner](https://github.com/siddharthkumarx/scrapeplanner) | Open-source command-line tool, published on PyPI: point it at a URL and it reports the cheapest polite way to collect that site's data. |
| [scrapewatch](https://github.com/siddharthkumarx/scrapewatch) | Free, open-source (MIT) Python library and CLI on PyPI: checks every scraper run, catches block and captcha pages that look like success, holds bad data back and shows the cost per usable record. |

## How the data stays reliable

- Every row is validated, and each run re-reads a sample from a second source.
- Doubtful values are held back, never guessed.
- Nothing goes silently missing: a page that could not be read is marked as not updated.
- Polite collection: public pages only, robots.txt respected.
- Fixes are included when a site changes.

## Tools

Python (async httpx) · Playwright · PostgreSQL · DuckDB · Docker Compose · Linux VPS · GitHub Actions CI · Cloudflare R2 · Google Sheets API · webhooks · Published Python packages: [scrapeplanner](https://pypi.org/project/scrapeplanner/) and [scrapewatch](https://pypi.org/project/scrapewatch/) (PyPI)

## Contact

[siddharth@steadydata.co](mailto:siddharth@steadydata.co) · [steadydata.co](https://steadydata.co) · [Agency partners](https://steadydata.co/partners/) · [LinkedIn](https://www.linkedin.com/in/siddharthkumarx/) · IST (UTC+5:30)

No sales calls needed. Everything by email.
