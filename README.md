[![Traffic Notebook CI](https://github.com/aruthra03v30/traffic-analysis-report/actions/workflows/notebook-ci.yml/badge.svg)](https://github.com/aruthra03v30/traffic-analysis-report/actions/workflows/notebook-ci.yml)

# Website Traffic Analysis 📈

A data analysis project exploring website interactions to understand user behavior, content performance, and engagement patterns. The project was completed for Alfido Tech using a Kaggle website traffic dataset.

## 🎯 Project Objectives
- Analyze pageview, click, and preview activity.
- Measure engagement using click-through rate (CTR).
- Explore traffic distribution across countries and cities.
- Identify popular artists and tracks.
- Present findings and practical optimization recommendations.

## 📂 Dataset
- **Source:** Kaggle – Website Traffic Analysis Dataset
- **Records:** 226,278
- **Fields include:** event, date, country, city, artist, album, track, ISRC, and link ID.
- **Event types:** pageview, click, and preview.

## 🧹 Data Preparation
The analysis includes:
- Removing duplicate records.
- Checking missing values.
- Standardizing event categories.
- Validating data types.
- Preparing the data for analysis.

## 📊 Key Performance Indicators
| Metric | Value |
|---|---:|
| Total records | 226,278 |
| Pageviews | 142,015 |
| Clicks | 55,732 |
| Previews | 28,531 |
| Click-through rate (CTR) | 39.24% |

*Values are reported from this project's analysis.*

## 🔍 Analysis & Visualizations
The project explores:
- Event distribution (pageviews, clicks, previews).
- Top countries by traffic.
- Cities with high engagement.
- Artist and track performance.
- User interaction funnel: pageview → click → preview.

## 💡 Findings
- Pageviews account for the largest share of recorded events.
- The reported CTR is 39.24%.
- “Jalebi Baby” is identified as the most popular track in this analysis.
- Traffic and engagement are concentrated among a smaller group of countries, artists, and tracks.

## 🛠️ Tools
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## ▶️ How to Explore
1. Open the notebook in this repository.
2. Make sure the dataset file is available in the location expected by the notebook.
3. Run the notebook cells to reproduce the data preparation, metrics, and visualizations.

## 👩‍💻 Author
**Aruthra V S**  
[GitHub profile](https://github.com/aruthra03v30)

---
This project demonstrates a practical workflow for exploring web engagement data and communicating data-driven observations.


## Run the notebook

### 1. Install Python dependencies

```bash
git clone https://github.com/aruthra03v30/traffic-analysis-report.git
cd traffic-analysis-report
python -m venv .venv
```

Activate the environment (Windows: `.venv\\Scripts\\activate`; macOS/Linux: `source .venv/bin/activate`) and install packages:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook
```

Open `WEBSITE_TRAFFIC_ANALYSIS_REPORT.ipynb` and run all cells from top to bottom.

### 2. Provide the dataset

The original notebook expects an archive named `archive (2).zip` containing `traffic.csv`. This dataset archive is not included in the repository. Place it beside the notebook when running locally, or upload it when prompted in Google Colab. Do not commit private or restricted datasets.

### 3. Verify the analysis

The notebook displays event counts, click-through rate, country/city breakdowns, artist/album/track popularity and charts. Results depend on the dataset supplied by the user. Install the dependencies first and run the notebook from a fresh kernel to verify the full workflow.

### Run the notebook from a fresh clone

The notebook now runs with the included **synthetic** sample CSV, so you can test the analysis without the original dataset archive. To reproduce the original report, provide the original ZIP containing `traffic.csv`. Do not present sample-data metrics as findings from the original dataset.


## 📸 Visualization Gallery

These charts are included with the project notebook and show the key views used to explore the supplied traffic dataset:

![Event distribution](event%20distribution.png)

![User interaction funnel](user%20funnel.png)

![Top countries](top%20countries.png)

![Top cities](top%20cities.png)

![Top artists and tracks](top%20artists.png)

![Top tracks](top%20tracks.png)
