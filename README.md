# Venture funding analysis

Spark Funds wants to invest $5 million to $15 million per round in English-speaking markets. Where have investors made deals of that size most often? I used pandas to work through 114,949 historical funding rounds, compare four funding types and rank sectors in the three markets that met the case study criteria.

[Read the notebook](investment_analysis.ipynb) · [Download the full dashboard](https://github.com/avneetxsingh/venture-funding-analysis/releases/download/v1.0.0/investment_dashboard.png) · [Run the sample](#run-the-sample)

## What I found

Venture was the only funding type with a mean round size inside the target range. Its **$11.75 million average** hid a much lower **$5 million median**. That gap is why I checked each round against the limits before counting deals.

After filtering by market, sector availability and round size, **13,012 rounds** qualified.

| Market | Qualifying rounds | Capital raised | Rounds in the largest named sector¹ |
| --- | ---: | ---: | ---: |
| United States | 12,063 | $107.76B | 2,714 |
| United Kingdom | 621 | $5.38B | 133 |
| India | 328 | $2.95B | 60 |

¹ The largest named sector in all three markets was **Social, Finance, Analytics, Advertising**. The catch-all “Others” ranked first everywhere. I would split it back into its underlying categories before picking an industry to research. A high deal count tells me where investors were active. It can't tell me which deals earned a return.

![Four charts showing counts, capital shares, round sizes and sector activity in the original case study](https://github.com/avneetxsingh/venture-funding-analysis/releases/download/v1.0.0/investment_dashboard.png)

## How I narrowed the search

1. **Keep one row per round.** I trimmed and lowercased company identifiers before a many-to-one left join. Seven rounds had no company match. Keeping them preserved the funding totals for the first comparison. The notebook checks row counts, unique round IDs and total dollars after the join.
2. **Compare like with like.** I excluded missing amounts from the averages. Seed averaged $0.72M, angel $0.96M and private equity $73.31M. The case uses the mean to choose a funding type, so the rest of the analysis focuses on venture.
3. **Rank markets before filtering individual deals.** I ranked countries by total venture dollars, took the top nine and applied the language screen. This answers a different question from ranking countries by the number of $5M–$15M deals.
4. **Count a round once.** I used the first category listed for each company, repaired corrupted category labels and reshaped the sector flags into a lookup. In the three markets, 226 rounds lacked a usable sector before the size filter. The notebook checks that the sector totals reconcile and identifies the most funded company in each market's two busiest sectors.

## Run the sample

The repository includes 29 fictional rounds so the whole notebook runs without an account, API key or external data download. I tested it with Python 3.13.7. Run these commands in PowerShell with Git and Python 3.13 installed.

```powershell
git clone https://github.com/avneetxsingh/venture-funding-analysis.git
cd venture-funding-analysis
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute investment_analysis.ipynb --output investment_analysis.executed.ipynb --ExecutePreprocessor.timeout=180
```

On macOS or Linux, use `python3.13` to create the environment and `.venv/bin/python` for the last two commands.

Open `investment_analysis.executed.ipynb` to see the tables and charts, or view `output/investment_dashboard.png`. The sample should produce **15 qualifying rounds worth $129 million** across the US (6), UK (5) and India (4). It includes both endpoints of the range, an unmatched company and a missing amount.

## Reproduce the historical analysis

The original Spark Funds case study supplied a historical [Crunchbase](https://www.crunchbase.com/) extract and a sector mapping. I couldn't verify redistribution rights, so the original files stay out of this repository. The figures above require that specific snapshot. The [sample files](sample/) show the required columns.

If you have the case files, put them in `data/` and rerun the last command.

| File | Contents |
| --- | --- |
| `companies.txt` | Tab-separated company IDs, names, categories and country codes, read as Latin-1 |
| `rounds2.csv` | Round IDs, company IDs, funding types and USD amounts, read as Latin-1 |
| `mapping.csv` | One row per category with a flag for each sector |

The notebook checks `data/`, then the working directory for Colab uploads, then `sample/`. It prints the selected folder and stops if a set is incomplete. In Colab, upload the three files to the runtime and run all cells. The image is saved in the runtime's `output/` folder.

For the language screen I used the first two tables on [Wikipedia's list of countries where English is an official language](https://en.wikipedia.org/wiki/List_of_countries_and_territories_where_English_is_an_official_language). The default lookup keeps the four matches from the original top nine. Set `refresh = True` in the country section to fetch the tables again, especially if you use a different set of markets. This optional step requires internet access and depends on the page layout.
