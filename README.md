# Travel Agency Customer Segmentation

**Business question:** Who are our loyal customers, when do they book, and which hotels are relevant to the next sales conversation?

The sales teams at two travel-agency branches use these Power BI reports to review booking histories and narrow hotel suggestions before a call. The reports cover about 4,500 customer records and are refreshed manually from private monthly exports. [Sales workflow](docs/decision-workflow.md#how-staff-use-it)

| Skill and setting | Applied example |
|---|---|
| Power Query and DAX · agency reports | Standardised variant hotel names for matching in Power Query and grouped customers into five lifecycle segments with DAX. [Hotel matching](docs/story.md#what-i-built) · [DAX rules](docs/dashboard.md#how-the-segmentation-is-defined) |
| Python · agency data preparation | Combined monthly exports and recovered the booking month from filenames to estimate booking lead time. [Export script](src/merger.py) · [LocationIQ hotel mapping](src/geocode.py) |
| SQL / SQLite · synthetic demo | Modelled bookings with customer, hotel and date dimensions. The joins preserved all 48 synthetic reservations as 48 matched booking fact rows. [Star schema](docs/end-to-end-bi-pipeline.md#star-schema-grain) · [Executed reconciliation](sql/RESULTS.md#pipeline-reconciliation) |

![Dashboard](assets/dashboard.png)

*Earlier Power BI export. The current model uses the shorter **Customers** KPI caption. [See the current model notes](docs/dashboard.md#insights).*

[Decision workflow and evidence](docs/decision-workflow.md) · [End-to-end BI pipeline](docs/end-to-end-bi-pipeline.md) · [▶ Run the public demo](#run-the-public-demo) · [SQL companion](sql/) · [QA & validation](#qa--validation) · [Full story](docs/story.md)

## Run the public demo

The demo uses **fully synthetic data**, generated locally without private files, credentials, or API requests.

1. Download this repository (Code → Download ZIP) and extract it, or clone it.
2. Install Python 3.10+ and a current [Power BI Desktop for Windows with PBIP/TMDL support](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview).
3. Close the project in Power BI Desktop, then run these commands from the repository folder:

```bash
python -m pip install -r requirements.txt
python scripts/setup_demo.py
```

4. Open `Travel-Agency-Mock.pbip` and select **Refresh**.

The script creates sample workbooks in `demo-data/` and updates the local project's `DemoDataFolder` Power Query parameter. If you move the repository, close Power BI Desktop and rerun the setup command. For another sample-data location, use `python scripts/setup_demo.py --data-dir "path/to/demo-data"`, or edit `DemoDataFolder` under **Transform data → Manage Parameters**.

Python generates the files on Windows, macOS, or Linux; viewing the report requires Power BI Desktop for Windows. No Power BI Service workspace or cloud refresh setup is required. If a map requests an online map service, the remaining report pages can still be reviewed offline.

The sample uses a fixed **2026 reference year**, invented identities, and matching keys across related tables. Its totals differ from the original project's screenshots and operational figures. [View all dashboard pages and segmentation notes](docs/dashboard.md).

## SQL evidence

The [SQL companion README](sql/README.md) explains the runnable Excel → raw → staging → star schema → KPI pipeline. The star layer contains `dim_customer`, `dim_hotel`, `dim_date` and the reservation-grain `fct_booking`; the existing marts retain lifecycle segmentation, hotel-key normalization, window functions and data-quality checks. The demo includes 30 customers and 6 hotels.

After installing the dependencies above, run it from the repository root:

```bash
python sql/run_demo.py
```

[Executed SQL results](sql/RESULTS.md) · [SQL data dictionary](sql/DATA_DICTIONARY.md)

## QA & Validation

[![Python and SQL tests](https://github.com/dogantunagerguz/travel-agency-customer-segmentation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/dogantunagerguz/travel-agency-customer-segmentation/actions/workflows/ci.yml)

**13 SQL data-quality controls · 23 automated tests.** The original nine controls and four star-schema relationship controls report zero issues; the test suite also checks that the committed SQL results match a fresh run.

| Test group | Tests | Coverage |
|---|---:|---|
| Demo sources and portability | 6 | Workbook/sheet/column references, related keys, relocation, repeatable sample values and preservation of existing files |
| SQL | 6 | Lifecycle distribution, source-to-fact counts, star-schema grain, thirteen quality controls and result-snapshot consistency |
| Money parsing and API-key configuration | 11 | Signed and locale-formatted amounts, Excel output and local configuration using test-only keys |

After installing the dependencies, run the same suite as GitHub CI:

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

[QA record, control definitions and coverage limits](docs/qa.md) · [Executed SQL results](sql/RESULTS.md) · [Test source](tests/)

These checks cover the public synthetic demo and Python/SQL code. The repository documents, but does not claim, a Power BI Service deployment; the public project refreshes in Power BI Desktop. They do not execute Power BI Desktop or its DAX engine, call the live geocoding API, or establish user acceptance or operational outcomes. Individual bad-data regression cases for all nine SQL controls remain to be added.

For the business context, design decisions, operational limitations, and original-data tooling, read the [full project story](docs/story.md).
