# Changelog

What changed in VPS Price Index, newest first. There are no version numbers or releases, so changes are grouped by month. The daily automatic price updates are summed up as one line per month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11

### Changed

- Docs: README rewritten in plain English, with a share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## 2026-10

### Changed

- Prices refreshed automatically every day, 29 updates (1 to 29 October).

## 2026-09

### Added

- First version: live VPS prices from the providers' own public pricing APIs (Vultr, Akamai/Linode, Scaleway, AWS Lightsail), with EUR prices turned into USD. No API keys and nothing typed by hand.
- A sortable web page of all plans, and the raw data as `plans.json`.
- A self-check script that tests the output before it is published.
- Prices are rebuilt every day by a GitHub Action.
- A dated record of price changes (`changes.html` and `changes.json`), rebuilt every day.
- A sitemap and robots file so the price-change page can be found by search engines.
- A record of each provider's partner programme (3 of 4 pay nothing).
- Docs: a Sponsor button (Buy Me a Coffee) and a contributing section.

### Changed

- Prices refreshed automatically every day, 14 updates (20 to 30 September).

### Fixed

- The price-change record now includes the same day's prices instead of being a day behind.
