# Accessories Data Cleaning & Exploratory Analysis

A practical Python project that turns an accessory catalogue into an analysis-ready dataset and explores item variants, styles, colours, acquisition sources and prices.

**222 variants · 72 distinct item names · 11 visualisations · Python / Pandas / Matplotlib / Seaborn**

> This is an independent portfolio project using a game-item catalogue, not customer transactions or real-world retail sales. Prices are catalogue values in the dataset; they are not revenue, demand or profitability measurements. The original dataset source URL and licence were not included in the supplied files, so no upstream attribution or licence is claimed here.

## Power BI dashboard

![Power BI dashboard](powerbi/images/01_dashboard.png)

72 accessories in 222 colour variants, modelled in Power BI from `accessories_clean.csv`.

- Average buy price **965**, average sell price **269**: the shop pays back **25%** of the buy price.
- **77%** of variants can be worn by villagers; 12 items are not for sale and are left out of price averages.
- Slicers: style, colour and source.

![How the data was cleaned](powerbi/images/02_how_the_data_was_cleaned.png)

**File:** [`powerbi/Accessories.pbix`](powerbi/Accessories.pbix). Open the `.pbix` in the free [Power BI Desktop](https://powerbi.microsoft.com/desktop/); the data is stored inside the file, so no setup is needed. Page 2 lists every cleaning decision.

## Project goals

- Distinguish missing values from meaningful markers such as `NFS` (not for sale) and `NA`.
- Prepare numeric prices and Boolean flags for reliable filtering and aggregation.
- Understand how variants are distributed across item names, styles, colours and sources.
- Compare buy and sell prices without inventing unavailable purchase prices.

## Repository contents

| File / folder | Purpose |
|---|---|
| `accessories.csv` | Original catalogue: 222 rows and 22 columns |
| `accessories_cleaning.ipynb` | Cleaning checks, transformations and exploratory analysis |
| `accessories_clean.csv` | Cleaned export: 222 rows and 20 columns, including `Not For Sale` |
| `Chart-plots/` | Eleven exported PNG charts |
| `accessories.csv .png` | Screenshot of the original table |
| `accessories_clean.csv .png` | Screenshot of the cleaned table |
| `requirements.txt` | Python analysis and notebook dependencies |

The original chart filenames are preserved, including the truncated `op 10 Accessories...` filename.

## Data dictionary

| Column | Meaning / treatment |
|---|---|
| `Name`, `Variation` | Item name and variant; a row represents a variant, not a sale |
| `DIY` | Craftable flag, converted from Yes/No to Boolean |
| `Buy` | Purchase value; `NFS` becomes missing, stored as nullable `Int64` in memory |
| `Sell` | Sell value supplied by the catalogue |
| `Color 1`, `Color 2` | Primary and secondary colour |
| `Size` | Catalogue size specification |
| `Miles Price` | Alternative acquisition price; `NA` becomes missing / nullable `Int64` |
| `Source`, `Source Notes` | Acquisition source and notes; 16 empty notes remain missing |
| `Seasonal Availability` | Availability information |
| `Mannequin Piece` | Yes/No flag converted to Boolean |
| `Version` | Catalogue version information |
| `Style`, `Label Themes` | Style and thematic labels |
| `Type` | Accessory type |
| `Villager Equippable` | Yes/No flag converted to Boolean |
| `Catalog` | Availability category used to derive `Not For Sale` |
| `Filename`, `Internal ID`, `Unique Entry ID` | Catalogue identifiers |
| `Not For Sale` | Added Boolean: `Catalog == 'Not for sale'` |

## Cleaning workflow

1. Load UTF-8 CSV with `keep_default_na=False` to preserve literal markers before interpreting them.
2. Inspect missing values, empty strings, duplicates and data types.
3. Convert blank `Source Notes` to `pd.NA`; retain missing notes rather than guessing them.
4. Inspect duplicates: **zero exact duplicate rows**, so no row removal is required.
5. Convert `Buy` from mixed text/numbers to nullable integers, preserving the 12 `NFS` entries as missing.
6. Derive the final `Not For Sale` flag from `Catalog`.
7. Convert `Miles Price` to nullable integers: 221 unavailable entries and one value of 400.
8. Check surrounding whitespace; no affected text entries were found. This is a check, not a claim that whitespace was removed.
9. Convert `DIY`, `Mannequin Piece` and `Villager Equippable` to Boolean.
10. Check price ranges and negative values, then export UTF-8 with BOM using `index=False`.

CSV does not preserve Pandas extension dtypes. Reloaded CSV columns may need explicit conversion back to nullable integers / Boolean types.

## Verified findings

Counts below were checked against the supplied CSV files.

| Metric | Result |
|---|---:|
| Variants / rows | 222 |
| Distinct item names | 72 |
| Exact duplicate rows | 0 |
| Numeric buy prices | 210 |
| Not-for-sale variants | 12 |
| Empty source notes | 16 |
| Variants sourced from Able Sisters | 204 |
| Most common style | Simple: 55 variants |
| Most common primary colour | Black: 31 variants |
| Most common secondary colour | Black: 63 variants |
| Buy-price range (available values) | 140–2,000 |
| Sell-price range | 10–2,000 |

`pacifier` and `round shades` each have eight variants. `Nook Inc. eye mask` has the highest sell value, 2,000. For the 210 rows with buy prices, the sell/buy ratio is approximately 0.25. This is a catalogue relationship, not a commercial profit margin.

## Visual analysis

![Variants by style](Chart-plots/Accessory%20Variants%20by%20Style.png)

![Buy versus sell prices](Chart-plots/Buy%20Price%20vs%20Sell%20Price%20-%20scatterplot.png)

The eleven charts cover:

1. Variant counts by style.
2. Variant counts by acquisition source.
3. Distribution of available buy prices.
4. Top ten item names by maximum sell price.
5. Variant counts by primary colour.
6. Variant counts by secondary colour.
7. Top ten item names by variant count.
8. Primary-colour heatmap for the first ten item names.
9. Secondary-colour heatmap for the first ten item names.
10. Buy-price boxplots by style.
11. Buy versus sell scatterplot coloured by style.

The first-ten heatmaps are subsets ordered by the grouped item names; they do not represent the entire catalogue or a ranking by popularity. Price plots exclude unavailable buy prices. Variant counts measure catalogue variety, not customer demand.

## Run the notebook

```bash
git clone https://github.com/mn3m2001/accessories-analysis.git
cd accessories-analysis
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS / Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab accessories_cleaning.ipynb
```

Run cells from top to bottom with the repository root as the working directory. The notebook also works in Google Colab after uploading `accessories.csv`. Its final download helper is Colab-specific; the local CSV export works without it.

Some saved outputs reflect interactive reruns and can differ from adjacent cells. A fresh top-to-bottom execution is the reference workflow. Exported chart images are supplied separately; the notebook displays plots but does not automatically save all PNGs.

## Skills demonstrated

Data-quality inspection, missing-value semantics, nullable dtypes, Boolean feature creation, descriptive statistics, grouping, crosstabs, categorical charts, histograms, boxplots, heatmaps, scatterplots and interpretation of analysis limitations.

## ملخص بالعربية

مشروع تطبيقي لتنظيف وتحليل كتالوج إكسسوارات يحتوي على **222 نسخة من 72 عنصرًا**. تمت مراجعة القيم المفقودة والتكرار وأنواع الأعمدة، وتحويل الأسعار إلى أرقام مع الحفاظ على معنى العناصر غير المتاحة للبيع، وتحويل حقول نعم/لا إلى قيم منطقية. يضم المشروع دفتر Python وملف بيانات منظمًا و11 رسمًا لتحليل الأنماط والألوان والمصادر والأسعار. البيانات تخص عناصر داخل لعبة وليست مبيعات حقيقية أو عملًا منفذًا لعميل.

Portfolio: [Abdo Elmenem](https://abdo-elmenem-portfolio.vercel.app/#data-analysis)
