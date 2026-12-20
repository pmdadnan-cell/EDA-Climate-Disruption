# EDA: Climate Disruption

How livable, farmable and economically promising is each country, based only on its climate?

This project pulls 19 years of climate data (2006–2024) for 243 countries and territories, cleans it, merges it into one table, and then grades every country on three questions:

1. *Living lifestyle*: would this be a comfortable, healthy place to live?
2. *Agriculture*: could you grow food here without fighting the weather?
3. *Economic potential*: does the climate help or hold back the economy?

It started as an exploratory data analysis (EDA) project for my Data Science course, and it grew as I kept asking new questions of the data.

---

## The data

Four climate variables, one row per country per year:

| Variable | Column | Unit | Where it comes from |
|---|---|---|---|
| Temperature | temp_c | °C | Copernicus ERA5, averaged over each country (via Our World in Data) |
| Rainfall | precip_mm | mm | Copernicus ERA5, via Our World in Data |
| Wind speed | ws10m_ms | m/s at 10 m | NASA POWER (MERRA-2) |
| Air pollution | pm25_ugm3 | µg/m³ | SatPM, Washington University in St. Louis (population-weighted) |

About 50 small countries and territories weren't covered by ERA5, so their temperature and rain come from NASA POWER instead.

Every country is identified by its *ISO3 code* (IND, USA, BRA…). Country names are spelled differently from one source to another, but the codes never change, so all merges use iso3.

---

## How it was built


raw CSVs  →  cleaning  →  transformation  →  final_data.csv  →  three analyses


*1. Cleaning*
- Dropped columns I didn't need (ws2m_ms, source, month).
- Converted monthly temperature and wind into yearly averages, so every file has one row per country per year.
- Removed 2025, because the PM2.5 data stops at 2024 and I wanted all four files to cover the same years.

*2. Transformation*
- Merged the four files on country, iso3 and year into transformed_data.csv.

*3. Final structure (final_data.csv)*
- Averaged the 19 years into a single row per country.
- Rain is stored as an *average monthly* figure, because my grading ranges are monthly.
- Graded each variable as best, medium or worst, and stored each grade as a 0/1 column. That makes filtering and counting much easier (for example, df["pm25_worst"].sum()).

| Variable | Best | Medium | Worst |
|---|---|---|---|
| Temperature | 18–30 °C | 10–17 or 31–35 °C | below 10 or above 35 °C |
| Rain (monthly) | 100–200 mm | 50–99 or 201–300 mm | below 50 or above 300 mm |
| Wind | 0–5 m/s | 5–10 m/s | above 10 m/s |
| PM2.5 | 0–25 µg/m³ | 25–40 µg/m³ | above 40 µg/m³ |

---

## The three analyses

### Living lifestyle → living_lifestyle.csv
Each variable earns points (best = 2, medium = 1, worst = 0), for a total out of 8:

| Points | Grade |
|---|---|
| 8 | *S*: everything is best |
| 6–7 | *A* |
| 4–5 | *B* |
| 2–3 | *C* |
| 0–1 | *D* |

Most countries land in A. Wind is almost never "worst", so nearly everyone picks up easy points there.

### Agriculture → agriculture.csv
Farming follows the *limiting-factor rule*: the weakest condition sets the limit. Great wind can't make up for having no water. Rain and temperature decide first, and wind matters least. Classes follow the FAO land-suitability scale:

- *S1*: highly suitable
- *S2*: moderately suitable
- *S3*: marginally suitable
- *N*: not suitable

### Economic potential → economic_growth.csv
Here the scoring changes, because the economy responds to climate differently from people or crops:
- *Mild-cool temperatures score highest.* Research shows productivity peaks around 13 °C, and heat lowers how much people can work.
- *Clean air scores high.* Pollution means sick workers and health costs.
- *Moderate wind beats calm air*, because 5–10 m/s is good for wind power.

Score = temperature × 3 + PM2.5 × 3 + rain × 2 + wind × 1 (0–18), grouped into High / Moderate / Low / Very Low.

As a sanity check, I compared the scores with World Bank GDP per person. "High" countries have a median GDP about 2.5× that of "Low" countries, and the correlation is +0.30. So climate matters, but it's clearly not the whole story: Qatar scores "Very Low" and is one of the richest countries on Earth, because of oil.

---

## Files

| File | What it is |
|---|---|
| temperature.csv, rain.csv, wind.csv, pm25.csv | the four cleaned datasets |
| transformed_data.csv | all four merged, one row per country per year |
| final_data.csv | one row per country, with 19-year averages and 0/1 grade columns |
| living_lifestyle.csv | country, iso3, ranking (S–D) |
| agriculture.csv | country, iso3, agriculture class (S1–N) |
| economic_growth.csv | country, iso3, score and potential |
| *.ipynb | notebooks for each step |

---

## Running it

You'll need Python 3 and a few libraries:

bash
pip install pandas numpy matplotlib seaborn plotly nbformat


Then open the notebooks in order: cleaning → transformation → final structure → analyses.

If the Plotly world map shows up blank in Jupyter, add this before plotting:

python
import plotly.io as pio
pio.renderers.default = "iframe"   # or "browser"


---

## Things to keep in mind

I'd rather be upfront about these than have them found later:

- *Country averages hide a lot.* India's average includes the Himalayas, and Russia's includes Siberia. A single number can't describe a whole country.
- *Wind is approximate.* NASA POWER only gives values at single points, so each country's wind is the average of 1–6 sample points.
- *Some PM2.5 values are estimated, not measured.* Kosovo and British Indian Ocean Territory had no PM2.5 data, so I filled them with averages of their neighbours. They're marked in the imputed column of pm25.csv.
- *Singapore's rain for 2021–2024 was removed.* The source values were physically impossible (above Singapore's all-time record), so I left them blank rather than use bad numbers.
- *The grading ranges are my own choices.* Change them and the grades change. For example, the USA, Germany and the UK average just under 10 °C, which my temperature ranges call "worst", even though they're major farming countries.
- *Correlation isn't causation.* Windier countries tend to have cleaner air, but within any one country a windier year doesn't mean cleaner air. The link comes from geography (windy coasts and islands versus calm, dusty interiors), not from wind cleaning the air.
- *Climate is only one piece.* None of these grades account for soil, money, infrastructure or politics.

---

## Sources

- Copernicus Climate Change Service, ERA5 reanalysis, processed by Our World in Data
- NASA POWER project (MERRA-2)
- Atmospheric Composition Analysis Group, Washington University in St. Louis (SatPM)
- World Bank GDP per capita, via Our World in Data
- FAO land-suitability classification (S1 / S2 / S3 / N)
- Burke, Hsiang & Miguel (2015), Global non-linear effect of temperature on economic production, Nature
