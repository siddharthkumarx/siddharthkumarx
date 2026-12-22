# Siddharth Kumar, Founder of SteadyData

**SteadyData tells online stores what their competitors changed: prices, sales, stock and new products, checked and sent as a report daily or weekly.**

[![Prices live in the public monitor](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsiddharthkumarx%2Fecommerce-price-monitor%2Fmain%2Fdata%2Fpublic%2Ffeed.json&search=%22rows_live%22%3A%5Cs%2A%28%5Cd%2B%29%28%5Cd%7B3%7D%29&replace=%241%2C%242&label=prices%20live&color=0B7468)](https://monitor.steadydata.co/) [![US online stores in the public monitor](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsiddharthkumarx%2Fecommerce-price-monitor%2Fmain%2Fdata%2Fpublic%2Ffeed.json&query=%24.monitor.stores_total&label=US%20online%20stores&color=0B7468)](https://monitor.steadydata.co/) [![Date of the latest published run](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsiddharthkumarx%2Fecommerce-price-monitor%2Fmain%2Fdata%2Fpublic%2Ffeed.json&query=%24.daily%5B-1%3A%5D.date&label=last%20checked&color=0B7468)](https://github.com/siddharthkumarx/ecommerce-price-monitor/blob/main/data/status.json)

**[Open the live monitor](https://monitor.steadydata.co/)** · **[Want this for your competitors? Free sample](https://steadydata.co/contact/)**

<a href="https://monitor.steadydata.co/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/siddharthkumarx/ecommerce-price-monitor/main/assets/hero-still.svg"><img src="https://raw.githubusercontent.com/siddharthkumarx/ecommerce-price-monitor/main/assets/hero.svg" width="100%" alt="The public price monitor's latest run: real price rows from US online stores, shown by store category, with the number of prices live and the date of the run."></picture></a>

SteadyData is a founder-led e-commerce price and stock monitoring service for DTC brands, Shopify stores and online retailers. It is run by its founder, Siddharth Kumar, entirely by email.

## What SteadyData does for a store

- Tracks competitor prices, sales, stock and catalog changes on the online stores you name.
- Sends a verified change report daily or weekly: Excel/CSV + PDF, or Google Sheets.
- Fixes are included when a site changes. Public data only.

## Proof you can open

| Project | What it shows | Live numbers |
|:---|:---|:---|
| **[Price monitor](https://monitor.steadydata.co/)** · [code and data](https://github.com/siddharthkumarx/ecommerce-price-monitor) | US online stores checked every day: prices, sales and stock, as a spreadsheet and a dashboard. | [![Stores updated in the latest run](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsiddharthkumarx%2Fecommerce-price-monitor%2Fmain%2Fdata%2Fbadges%2Fstores-updated.json)](https://github.com/siddharthkumarx/ecommerce-price-monitor/blob/main/data/status.json) [![Daily runs on time since 22 Nov](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsiddharthkumarx%2Fecommerce-price-monitor%2Fmain%2Fdata%2Fbadges%2Fon-time-runs.json)](https://github.com/siddharthkumarx/ecommerce-price-monitor/blob/main/data/status.json) |
| **[Same product, many stores](https://compare.steadydata.co/)** · [code and data](https://github.com/siddharthkumarx/cross-store-price-comparison) | The same products compared across US online stores, matched by barcode, with the lowest price and the price gap. | On the dashboard |
| **[Tech jobs pipeline](https://jobs.steadydata.co/)** · [code and data](https://github.com/siddharthkumarx/job-postings-pipeline) | Every open job at 1,500 US tech companies, collected daily into one clean table. | [![Open roles in the latest run](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fsiddharthkumarx%2Fjob-postings-pipeline%2Fmain%2Fpublic%2Fbadges%2Fjobs-tracked.json)](https://github.com/siddharthkumarx/job-postings-pipeline/blob/main/public/status.json) |

More to read: [US online store prices, November 2026](https://steadydata.co/insights/us-online-store-prices-november-2026/) · [guides for store owners](https://steadydata.co/guides/) · [agency partners](https://steadydata.co/partners/)

## How the data stays reliable

- Every row is validated, and each run re-reads part of its prices from a second source.
- Doubtful values are held back, never guessed.
- Nothing goes silently missing: a page that could not be read is marked as not updated.
- Polite collection: public pages only, robots.txt respected.

## Open-source tools for developers

- [scrapewatch](https://github.com/siddharthkumarx/scrapewatch) ([PyPI](https://pypi.org/project/scrapewatch/)): a free Python library and CLI that checks every scraper run, catches block and captcha pages that look like success, and holds bad data back.
- [scrapeplanner](https://github.com/siddharthkumarx/scrapeplanner) ([PyPI](https://pypi.org/project/scrapeplanner/)): point it at a URL and it reports the cheapest polite way to collect that site's data.

Built with Python (async httpx), Playwright, PostgreSQL, DuckDB, Docker Compose, Linux VPS, GitHub Actions, Cloudflare R2, Google Sheets API and webhooks.

## Contact

[siddharth@steadydata.co](mailto:siddharth@steadydata.co) · [steadydata.co](https://steadydata.co) · [siddharthkumar.com](https://siddharthkumar.com) · [LinkedIn](https://www.linkedin.com/in/siddharthkumarx/) · IST (UTC+5:30)

No sales calls needed. Everything by email.
