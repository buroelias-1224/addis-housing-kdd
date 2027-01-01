# Rental and sale prices in Addis Ababa

Was the price gap between Bole and Lemi Kura as large for sales as it was for rent? This Knowledge Discovery in Databases (KDD) project compares advertised housing prices in 11 subcities from January 2017 to April 2024.

[Read the analysis](Addis-Housing-KDD.ipynb) · [View the presentation source](docs/index.html) · [Data source](https://doi.org/10.5281/zenodo.11205969)

## Team members

- Hermela Zerihu
- Wintana Demoz
- Kalab Zewedagegnew
- Abenezer Yirga
- Efrata Elias
- Buro Elias
- Sifen Abebe

## Main finding

The gap was larger for rentals. Median monthly asking rent per square metre in Bole was **1.99 times** the figure in Lemi Kura. For sale listings the ratio was **1.22**.

| Subcity | Monthly rent per m² | Sale price per m² | Rental ads | Sale ads |
| --- | ---: | ---: | ---: | ---: |
| Bole | 159.5 ETB | 24,459.9 ETB | 1,702 | 7,492 |
| Lemi Kura | 80.2 ETB | 20,103.0 ETB | 1,536 | 13,811 |

![Two bar charts comparing median adjusted asking rent and sale price per square metre in 11 subcities](docs/subcities.png)

All prices are inflation-adjusted Ethiopian birr (ETB). The ads cover different homes and do not tell us what tenants or buyers finally paid.

## Explore the project

**Interactive presentation.** Download this repository, extract it and open [docs/index.html](docs/index.html) in a browser. It works offline. Use the arrow keys to move between slides. Press **6** to compare apartment sizes or **N** to show speaker notes.

**Example.** On slide 6, select Rent and Bole. For the hypothetical 2023 apartment, increasing the floor area from 100 m² to 120 m² changes the random forest estimate from 14,921 to 16,469 ETB per month. The presentation includes 606 saved scenarios. The notebook computes predictions directly.

## Run the notebook

In [Google Colab](https://colab.research.google.com/), open the **GitHub** tab and paste this repository's URL. Select the notebook and run all cells. The first run downloads the public CSV, approximately 78 MB, unless a local copy already exists.

For a local run with Python 3.12, open PowerShell in the project folder and run these commands.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab Addis-Housing-KDD.ipynb
```

Run the cells in order. The notebook saves four charts and four summary tables in the local `out/` folder. The final cell lets you change the size, subcity and market without retraining the models.

## Methods and results

Of 85,400 original ads, 44,836 remained after selection and cleaning. The analysis uses DuckDB for the location and time comparisons, K-means for grouping homes, and separate regression models for 6,004 rental and 38,832 sale ads.

Data selection filtered 85,400 raw online housing ads (2017–2024 across 11 websites) to keep only houses and apartments, separating the rent and sale markets from the start.

Cleaning removed 20,052 exact duplicates, 1,921 invalid ads, 3,491 source-flagged outliers, and 5,761 estimated sizes, and linked near-copies into `ad_group` to avoid data leakage.

| Test result | Monthly rent | Sale price |
| --- | ---: | ---: |
| Linear regression R² | 0.710 | 0.710 |
| Random forest R² | 0.777 | 0.801 |
| Random forest mean absolute error | 5,398 ETB | 1,067,775 ETB |

The models used the same 80/20 split within each market. R² measures explained variation in log adjusted asking prices. The error amounts are in birr. The random split measures performance within the period covered by the ads.

Five-fold predictions helped identify 154 rental and 1,242 sale listings with unusually large errors. These are candidates for review. An error alone cannot establish why the price differs.

## Working together

Use a separate branch for each change. In the pull request, explain the change and how you checked it. Coordinate notebook edits first to avoid editing the same cell at the same time. Keep the downloaded CSV, local environments and private contact details out of commits.

## Dataset credit

Eyayaw Beze (2024). [Georeferenced real estate data for Addis Ababa](https://doi.org/10.5281/zenodo.11205969), version 1. Zenodo. The source dataset is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The notebook filters the listings, calculates new features, fits models and generates the summary charts used here.
